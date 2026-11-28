
# Portable Chess Core

**Scope:** A single chess engine in platform-neutral pseudocode, sized for 16K–32K machines, implementable across every platform in the Pre-1990 emulation campaign.

**Design decisions (confirmed):**
- **Full FIDE rules**: all piece moves, castling, en passant, promotion, 50-move rule, threefold repetition.
- **Two-player hotseat core**; the AI is an **optional plug-in module** (machines with headroom add the minimax evaluator, 16K floor machines run the rules engine alone).
- **I/O varies per computer**: the core exposes abstract input/output hooks; each platform port implements its own display (text board print, memory-mapped screen, graphics tiles) and input (keyboard, joystick, whatever the machine has).

---

## 1. Memory budget (target)

| Region | Size | Notes |
|---|---|---|
| Board + state | ~48 bytes | 0x88 board = 128 bytes; mailbox alternative = 64 + 10 |
| Move generation scratch | ~256 bytes | Undo stack, move list |
| Repetition hash list | ~64 bytes | 32 positions × 2-byte hash |
| Core code | 4–6K | Rules + I/O hooks (in machine code terms; interpret loosely for high-level ports) |
| AI module (optional) | 6–10K | 2–3 ply alpha-beta, reuse move generator |

---

## 2. Data model

### 2.1 Board representation: 0x88

A 128-byte linear array. Square index = `rank * 16 + file`. Off-board detection is a single AND: `index AND 0x88 ≠ 0` means off-board. This is chosen because it is the cheapest correct scheme to express across wildly different CPUs (8-bit, 16-bit, 32-bit) and needs no division.

```
CONST BOARD_SIZE = 128   // 0x88 layout

// Piece encoding: one byte per square
//   bits 0-2 : piece type   0=empty 1=pawn 2=knight 3=bishop 4=rook 5=queen 6=king
//   bit  3   : colour       0=white 1=black
// Piece byte = colour_bit*8 + type

EMPTY = 0
PAWN = 1 ... KING = 6
WHITE = 0, BLACK = 8   // colour bits

ARRAY board[0..127] OF BYTE

// State (one byte each)
VAR side_to_move        : BYTE      // WHITE or BLACK
VAR castling_rights     : BYTE      // bit0=WK, bit1=WQ, bit2=BK, bit3=BQ
VAR ep_square           : BYTE      // 0x88 index of en-passant target square, or NONE
VAR halfmove_clock      : BYTE      // for 50-move rule
VAR fullmove_number    : BYTE/WORD
ARRAY rep_hash[0..31]  OF WORD      // rolling hashes for threefold repetition
VAR rep_count           : BYTE

VAR king_square[0..1] : BYTE        // cached king locations (index by colour_bit/8)
```

### 2.2 Offsets

```
// Knight and king use offset lists; sliding pieces use direction lists.
ARRAY N_OFFS = [-33, -31, -18, -14, +14, +18, +31, +33]
ARRAY K_OFFS = [-17, -16, -15, -1, +1, +15, +16, +17]
ARRAY B_DIRS = [-17, -15, +15, +17]
ARRAY R_DIRS = [-16, -1, +1, +16]
// Queen: B_DIRS followed by R_DIRS (8 directions total)
```

### 2.3 Move record

A move is packed into **two bytes** so lists stay small on 8-bit machines:

```
// Byte 1: from_square (0..127)
// Byte 2: bits 0-6 = to_square
//         bit  7   = promotion flag (promo piece type implied QUEEN;
//                    human promotion via PROMOTE command re-issues move)
```

For the undo stack, a full undo record is stored when a move is made:

```
STRUCT undo_rec:
    move        : WORD      // the 2-byte move
    captured    : BYTE      // piece taken (EMPTY if none; pawn for en passant)
    ep_before   : BYTE
    castle_before: BYTE
    halfmove_before: BYTE
    rep_count_before: BYTE
    promoted    : BYTE      // pawn if this move was a promotion
END

STACK undo_stack[0..255] OF undo_rec    // 256 half-moves deep is ample
```

---

## 3. Abstract I/O hooks (platform-specific)

Each port implements these five procedures; the core never touches hardware directly:

```
PROC hook_print_board()              // render `board` however the machine displays
PROC hook_print_text(s)              // status / error messages
FUNC hook_get_command() -> cmd       // returns a parsed command (see §6)
PROC hook_notify_event(e)            // check, checkmate, stalemate, draw conditions
```

This is the "I/O varies by computer" decision: a TRS-80 Model III port prints ASCII; a BBC Micro port could use MODE 2 graphics; an Apple II port uses the 40-column text screen. The core is identical everywhere.

---

## 4. Move generation

### 4.1 Legal move generation via make/unmake

To keep code tiny, pseudo-legal moves are generated, then filtered by make → "is own king attacked?" → unmake. No separate legality logic is duplicated per piece.

```
FUNC gen_moves(colour) -> list OF move:
    moves = empty list
    FOR sq = 0 TO 127:
        IF sq AND 0x88 ≠ 0 THEN CONTINUE        // skip off-board holes
        p = board[sq]
        IF p = EMPTY OR colour_of(p) ≠ colour THEN CONTINUE
        type = p AND 7
        SELECT type:
            PAWN   -> gen_pawn(sq, colour, moves)
            KNIGHT -> gen_leaper(sq, N_OFFS, colour, moves)
            KING   -> gen_leaper(sq, K_OFFS, colour, moves)
                     gen_castling(sq, colour, moves)
            BISHOP -> gen_slider(sq, B_DIRS, colour, moves)
            ROOK   -> gen_slider(sq, R_DIRS, colour, moves)
            QUEEN  -> gen_slider(sq, B_DIRS, colour, moves)
                     gen_slider(sq, R_DIRS, colour, moves)
    RETURN moves
```

```
PROC gen_leaper(sq, offsets, colour, moves):
    FOR EACH o IN offsets:
        t = sq + o
        IF t AND 0x88 ≠ 0 THEN CONTINUE
        IF board[t] ≠ EMPTY AND colour_of(board[t]) = colour THEN CONTINUE
        add move(sq, t) to moves
```

```
PROC gen_slider(sq, dirs, colour, moves):
    FOR EACH d IN dirs:
        t = sq + d
        WHILE t AND 0x88 = 0:
            IF board[t] = EMPTY:
                add move(sq, t) to moves
            ELSE:
                IF colour_of(board[t]) ≠ colour:
                    add move(sq, t) to moves       // capture
                BREAK
            t = t + d
```

```
PROC gen_pawn(sq, colour, moves):
    fwd = (colour = WHITE ? +16 : -16)
    start_rank = (colour = WHITE ? 1 : 6)
    promo_rank = (colour = WHITE ? 7 : 0)
    // single push
    t = sq + fwd
    IF board[t] = EMPTY:
        add_pawn_move(sq, t, promo_rank, moves)
        IF rank(sq) = start_rank AND board[sq + 2*fwd] = EMPTY:
            add move(sq, sq + 2*fwd) to moves
    // captures, including en passant
    FOR EACH c IN [fwd-1, fwd+1]:
        t = sq + c
        IF t AND 0x88 ≠ 0 THEN CONTINUE
        IF board[t] ≠ EMPTY AND colour_of(board[t]) ≠ colour:
            add_pawn_move(sq, t, promo_rank, moves)
        ELSE IF t = ep_square AND board[t] = EMPTY:
            add move(sq, t) to moves            // en passant; flagged at make-time
```

`add_pawn_move` sets the promotion bit when `rank(t) = promo_rank`. (Human promotion choice is handled at command level, §6; the AI plug-in promotes to queen.)

### 4.2 Castling

```
PROC gen_castling(sq, colour, moves):
    // rights bits: bit0 WK, bit1 WQ, bit2 BK, bit3 BQ
    IF colour = WHITE:
        base = 0;  home = E1
    ELSE:
        base = 2;  home = E8
    IF sq ≠ home THEN RETURN                     // king must be on home square
    IF king_in_check(colour) THEN RETURN         // no castling out of check
    // King side
    IF castling_rights bit (base+0) set
       AND board[home+1] = EMPTY AND board[home+2] = EMPTY
       AND NOT attacked(home+1, enemy) AND NOT attacked(home+2, enemy):
        add move(home, home+2) to moves
    // Queen side
    IF castling_rights bit (base+1) set
       AND board[home-1] = EMPTY AND board[home-2] = EMPTY AND board[home-3] = EMPTY
       AND NOT attacked(home-1, enemy) AND NOT attacked(home-2, enemy):
        add move(home, home-2) to moves
```

---

## 5. Make / unmake and attack detection

### 5.1 `attacked(sq, by_colour)`

```
FUNC attacked(sq, by_colour) -> BOOL:
    // pawn attackers
    fwd = (by_colour = WHITE ? -16 : +16)        // look "behind" from sq
    FOR EACH c IN [fwd-1, fwd+1]:
        t = sq + c
        IF t AND 0x88 = 0 AND board[t] = PAWN OR by_colour THEN RETURN TRUE
    // knight and king attackers
    FOR EACH o IN N_OFFS: t = sq + o
        IF on_board(t) AND board[t] = KNIGHT OR by_colour THEN RETURN TRUE
    FOR EACH o IN K_OFFS: t = sq + o
        IF on_board(t) AND board[t] = KING OR by_colour THEN RETURN TRUE
    // sliding attackers: bishop/queen diagonals, rook/queen ranks+files
    FOR EACH d IN B_DIRS:
        t = sq + d
        WHILE on_board(t):
            IF board[t] ≠ EMPTY:
                IF colour_of(board[t]) = by_colour AND
                   (type is BISHOP OR QUEEN) THEN RETURN TRUE
                BREAK
            t = t + d
    FOR EACH d IN R_DIRS:   // same walk for ROOK/QUEEN
        ...
    RETURN FALSE
```

### 5.2 `make_move(m)`

```
PROC make_move(m):
    push undo_rec(m, board[to(m)], ep_square, castling_rights,
                  halfmove_clock, rep_count, EMPTY)

    frm = from(m);  to = to(m)
    piece = board[frm];  colour = colour_of(piece);  type = piece AND 7

    // en passant capture: remove the pawn behind the target square
    IF type = PAWN AND to = ep_square AND board[to] = EMPTY:
        board[to - (colour=WHITE? +16 : -16)] = EMPTY
        undo_rec.captured = pawn of enemy colour

    board[to] = board[frm];  board[frm] = EMPTY

    // promotion (queen default; PROMOTE command re-makes with chosen piece)
    IF type = PAWN AND rank(to) = promo_rank(colour):
        board[to] = queen of colour
        undo_rec.promoted = pawn of colour

    // castling: move the rook too
    IF type = KING AND ABS(file(to)-file(frm)) = 2:
        IF to > frm:  move rook frm+3 -> frm+1     // king side
        ELSE:         move rook frm-4 -> frm-1     // queen side

    // update castling rights: king move clears both; rook move/capture clears one
    IF type = KING: clear rights bits for colour
    IF frm or to = H1: clear bit0     IF frm or to = A1: clear bit1
    IF frm or to = H8: clear bit2     IF frm or to = A8: clear bit3

    // en passant target square: set only on double pawn push
    ep_square = (type = PAWN AND ABS(to - frm) = 32) ? (frm+to)/2 : NONE

    // clocks and repetition
    IF type = PAWN OR undo_rec.captured ≠ EMPTY: halfmove_clock = 0
    ELSE: halfmove_clock = halfmove_clock + 1
    IF colour = BLACK: fullmove_number = fullmove_number + 1
    side_to_move = enemy of side_to_move
    rep_hash[rep_count] = hash_position(); rep_count = rep_count + 1
    IF type = KING: king_square[colour/8] = to
```

`unmake_move()` pops the undo record and reverses each field explicitly (no board recomputation). Because every state variable is restored from the record, make/unmake is safe for the AI's search as well.

### 5.3 Legality filter

```
FUNC legal_moves(colour) -> list:
    result = empty
    FOR EACH m IN gen_moves(colour):
        make_move(m)
        IF NOT attacked(king_square[colour/8], enemy(colour)):
            add m to result
        unmake_move()
    RETURN result
```

---

## 6. Game state, end conditions, and commands

### 6.1 Status after every move

```
FUNC game_status() -> status:
    moves = legal_moves(side_to_move)
    in_check = attacked(king_square[side/8], enemy(side))
    IF moves is empty:
        IF in_check THEN RETURN CHECKMATE
        ELSE RETURN STALEMATE
    IF halfmove_clock ≥ 100 THEN RETURN DRAW_50_MOVE
    IF count rep_hash[0..rep_count-1] entries equal to current hash ≥ 3:
        RETURN DRAW_REPETITION
    IF NOT in_check AND legal_moves(colour) count ... (insufficient material check, optional):
        RETURN DRAW_MATERIAL      // K vs K, K+B vs K, K+N vs K — cheap check, optional
    RETURN in_check ? CHECK : PLAYING
```

### 6.2 Command set (platform hook translates input to these)

```
MOVE <from><to>       e.g. "E2E4"; legality verified against legal_moves
PROMOTE <piece>       after a promotion move, choose N/B/R/Q (default Q)
CASTLE                shorthand; or just KING move E1G1
UNDO                  pop undo_stack and unmake (allowed in hotseat play)
NEW                   reset to initial position
PRINT                 re-render board (hook_print_board)
RESIGN                end game
```

---

## 7. Main loop

```
PROC main():
    init_board()
    hook_print_text("WHITE to move. Enter moves as E2E4.")
    LOOP:
        hook_print_board()
        status = game_status()
        IF status = CHECKMATE: hook_notify_event(checkmate); BREAK
        IF status = STALEMATE or DRAW_*: hook_notify_event(status); BREAK
        IF status = CHECK: hook_notify_event(check)

        cmd = hook_get_command()
        CASE cmd OF:
            MOVE:  IF cmd.move IN legal_moves(side_to_move):
                       make_move(cmd.move)
                       handle pending promotion query (hook-dependent)
                   ELSE: hook_print_text("Illegal move")
            UNDO:  unmake_move() (twice if AI module plays one side)
            NEW:   init_board()
            RESIGN: hook_notify_event(resign); BREAK
            OTHERWISE: hook_print_text("Unknown command")
    END LOOP
```

---

## 8. Optional AI plug-in module

Loaded only on machines with headroom (upper 16K–32K range and beyond). Depends only on `legal_moves`, `make_move`, `unmake_move`, so the core is untouched.

```
ARRAY PIECE_VAL = [0, 100, 320, 330, 500, 900, 20000]   // P N B R Q K
// small piece-square bonuses for pawns/knights optional; omit at 16K

FUNC evaluate() -> INT:
    // material only (plus optional mobility term = move count difference)
    score = 0
    FOR sq over board: score += (colour=WHITE ? +val : -val) of board[sq]
    RETURN score relative to side_to_move

FUNC search(depth, alpha, beta) -> INT:      // negamax + alpha-beta
    IF depth = 0: RETURN evaluate()
    best = -INFINITY
    FOR EACH m IN legal_moves(side_to_move):  // move ordering: captures first
        make_move(m)
        v = -search(depth - 1, -beta, -alpha)
        unmake_move()
        IF v > best: best = v
        IF v > alpha: alpha = v
        IF alpha ≥ beta: BREAK               // prune
    RETURN best

PROC ai_play():
    best_move = none; best_score = -INFINITY
    FOR EACH m IN legal_moves(side_to_move):
        make_move(m)
        v = -search(2, -INFINITY, +INFINITY)   // 3-ply total
        unmake_move()
        IF v > best_score: best_score = v; best_move = m
    make_move(best_move)
```

Notes:
- At 3 ply with material-only evaluation, undo-stack depth is ≤ 3 × ~40 moves ≈ 120 records; the 256-deep stack covers it.
- 16K floor machines omit the whole module and remain two-player.
- Move ordering (captures first) roughly halves node counts for free.

---

## 9. Porting checklist (per platform)

1. **Byte layout**: confirm BYTE = 8 bits, WORD = 16 bits (they are on every campaign machine; word-addressed machines like some Olivetti/PDP-11 targets map BYTE to a char cell).
2. **Signed arithmetic**: `ABS` and negative offsets need care on machines without signed byte ops (6502, 8080): express offsets as unsigned with explicit borrow, or index from a midpoint base.
3. **I/O hooks**: implement the five hook procedures; everything else is untouched.
4. **Stack depth**: minimum ~32 undo records for hotseat-only; 256 with the AI module.
5. **Timing**: no timing assumptions in the core; AI search uses fixed depth, never wall-clock.
6. **Confidence marks**: follow house conventions, mark per-port notes [C]/[S]/[TBD].