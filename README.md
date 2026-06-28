# 8-Bit Adder (ripple-carry)

This is a plain **8-bit binary adder**, the same kind found in any chip: it takes two 8-bit
numbers — **A** (`A8…A1`) and **B** (`B8…B1`) — plus a **carry-in** (`C0`), and produces their
8-bit **sum** (`S8…S1`) and a final **carry-out** (`C8`). It just adds; it does **not** care
whether the bits are meant as signed or unsigned numbers.

The carry-in/carry-out make it a general building block — tie `C0 = 0` to add two numbers on
their own, or chain several of these to add wider numbers. (Signed arithmetic, subtraction and
overflow flags are the job of the **ALU** built *around* this adder, not of the adder itself.)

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
carry-in. The carry "ripples" from the least-significant bit (`FA1`, on the right) up to the
most-significant (`FA8`, on the left):

<img src="images/wiring.png" width="900">

- The two operands sit in **two boxes side by side at the bottom** — `Input A` (green) and
  `Input B` (cyan) — each one **8 separate bit-squares** (`A1…A8`, `B1…B8`).
- For each bit `n`, `An` (green) goes into the full adder's first input and `Bn` (cyan) into its
  second; the **Sum** box is on **top**, with `Sn` driven straight up out of `FAn`.
- `FA1` gets carry-in `C0` (tie it to `0` to add two numbers on their own); the red carry chain
  ripples right → left.
- The last carry `C8` comes out the **top-left** — it's the **9th bit** of the answer (the
  carry-out).

This is the simplest adder to build and understand. (It's "slow" only because each carry waits
for the one before it — fine for a learning CPU.)

> **Where signed numbers / subtraction live:** they are **not** part of this adder. An **ALU**
> wraps extra logic *around* it — e.g. XOR gates on the `B` inputs plus the carry-in to flip the
> sign, and a `C7 ⊕ C8` overflow flag — but the adder shown here stays a plain binary adder.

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
- M. M. Mano, *Digital Design*, Pearson (binary adders).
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
