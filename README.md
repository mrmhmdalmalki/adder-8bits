# 8-Bit Adder (ripple-carry, two's-complement)

This is an **8-bit adder**: it takes two 8-bit numbers — **A** (`A7…A0`) and **B** (`B7…B0`) —
and produces their 8-bit **sum** (`S7…S0`) plus a final **carry-out** (`C8`). It is the heart of
a CPU's arithmetic unit.

It works on **two's-complement** numbers, which means the very same circuit handles **signed**
values (positive *and* negative) and, with one small trick, **subtraction** too.

### Symbol

<img src="images/symbol.png" width="420">

---

## How it adds — the full adder

Adding binary numbers is just like adding decimal by hand: add each column, and **carry** into
the next. The "add one column" cell is the **full adder** — it adds three bits (`A`, `B`, and the
carry coming in) and produces a sum bit and a carry going out:

```
Sum   = A XOR B XOR Cin
Cout  = (A AND B)  OR  ( (A XOR B) AND Cin )
```

<img src="images/circuit.png" width="760">

That's **two XOR + two AND + one OR** per cell (it's literally two half-adders feeding an OR).

---

## Putting eight of them together — ripple carry

Chain **eight full adders**, one per bit, and feed each one's carry-out into the next one's
carry-in. The carry "ripples" from the least-significant bit (`FA0`, on the right) up to the
most-significant (`FA7`, on the left):

<img src="images/wiring.png" width="900">

- The two operands sit in **two boxes side by side at the bottom** — `Input A` (green) and
  `Input B` (cyan) — each one **8 separate bit-squares**.
- For each bit `b`, `Ab` (green) goes into the full adder's first input and `Bb` (cyan) into its
  second; the **Sum** box is on **top**, with `Sb` driven straight up out of `FAb`.
- `FA0` gets carry-in `C0 = 0` (for plain addition); the red carry chain ripples right → left.
- The last carry `C8` comes out the **top-left** — it's the **9th bit** of the answer (a carry/overflow).

This is the simplest adder to build and understand. (It's "slow" only because each carry waits
for the one before it — fine for a learning CPU.)

---

## Two's complement — signed numbers and subtraction

The same 8 bits can mean an **unsigned** number `0…255`, *or* a **signed** number `−128…+127`
using **two's complement**. This is the representation every real CPU uses, because **one adder
does everything.**

**How a negative number is written:** to get `−N`, take `+N`, **flip every bit, then add 1.**

| Decimal | Two's-complement byte |
|:--:|:--:|
| `+5` | `0000 0101` |
| `−5` | `1111 1011`  (flip `0000 0101` → `1111 1010`, +1) |
| `−1` | `1111 1111` |
| `−128` | `1000 0000` |
| `+127` | `0111 1111` |

The **top bit is the sign** (`0` = positive, `1` = negative).

**Why it's great:** to add a positive and a negative number, you **just add the bits normally** —
this exact ripple-carry adder gives the right signed answer, no special case. Example `7 + (−5)`:

```
   0000 0111   ( +7 )
 + 1111 1011   ( −5 )
 -----------
  10000 0010   ->  carry out C8 is discarded, result = 0000 0010 = +2   ✓
```

**Subtraction for free:** `A − B = A + (−B) = A + (flip B) + 1`. So to make this adder
**subtract**, add two things:
1. an **inverter (NOT gate) on each B bit** — controlled by a "subtract" line, usually an
   **XOR gate** on each `Bb` (XOR with 0 = pass through, XOR with 1 = flip), and
2. feed that same subtract line into **`C0`** (the carry-in) — that's the "`+1`".

With `subtract = 0` it adds; with `subtract = 1` it subtracts. (This add/subtract upgrade is a
natural next board to build on top of this one.)

**Overflow (signed):** the answer is too big for 8 bits when the carry **into** the top bit
differs from the carry **out** of it — i.e. `C7 ≠ C8`. (Equivalently: adding two numbers of the
*same* sign produced a result of the *opposite* sign.) A real ALU taps `C7` and `C8` into an XOR
to make an **overflow flag**.

---

## Building it on a breadboard

This has **no parts of its own** — it's **eight full adders**, and each full adder is built from
finished **XOR, AND, and OR** gate boards from this project:

| Block (per full adder) | Build guide | Count |
|:--|:--|:--:|
| XOR | [xor-gate](https://github.com/mrmhmdalmalki/xor-gate) | 2 |
| AND | [and-gate](https://github.com/mrmhmdalmalki/and-gate) | 2 |
| OR  | [or-gate](https://github.com/mrmhmdalmalki/or-gate)   | 1 |

**Per full adder:** 2 XOR + 2 AND + 1 OR.
**For all 8 bits:** **16 XOR + 16 AND + 8 OR** gate boards.

Wire them per the picture above: `A` and `B` bits to each full adder, carry-out → next carry-in,
`C0 = 0`. All boards share one **+5 V** rail and one **GND**. Set `A` and `B` with SPDT switches
(16 of them) and read `S` + `C8` on the output LEDs.

> Heads-up: built fully from transistors this is a big machine — roughly **200 × 2N3904 + 200 ×
> 2N3906**. That's expected for a real 8-bit adder (~88 gates). For a kit you'd usually build and
> test **one full adder** first, then replicate it 8 times.

---

## Standards and references

- *Adder (electronics) — ripple-carry*, Wikipedia ([wikipedia.org](https://en.wikipedia.org/wiki/Adder_(electronics)#Ripple-carry_adder)).
- *Two's complement*, Wikipedia ([wikipedia.org](https://en.wikipedia.org/wiki/Two%27s_complement)).
- M. M. Mano, *Digital Design*, Pearson (binary adders, two's complement).
- D. A. Patterson and J. L. Hennessy, *Computer Organization and Design* (arithmetic, ALU).
- T. L. Floyd, *Digital Fundamentals*, Pearson.

---

## Regenerating the diagrams

```bash
pdflatex circuit.tex      # the full-adder cell
pdflatex symbol.tex
pdflatex wiring.tex        # the whole 8-bit picture
pdftoppm -png -r 400 circuit.pdf images/circuit
pdftoppm -png -r 400 symbol.pdf  images/symbol
pdftoppm -png -r 300 wiring.pdf  images/wiring
```
