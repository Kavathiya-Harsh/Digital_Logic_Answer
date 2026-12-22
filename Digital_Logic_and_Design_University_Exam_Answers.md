# Digital Logic and Design — University Examination Answer Sheet

> **Complete study guide • 15 three-mark questions • 15 six-mark questions • worked conversions • Boolean algebra • K-maps • circuits • truth tables • counters • FSM diagrams**
>
> **How to study:** Read the definition, understand the worked example, redraw the diagram, and then practise the answer without looking. Tables and diagrams are designed to be easy to reproduce in a handwritten examination.

---

## 📚 Contents

- [Quick Learning Map](#quick-learning-map)
- [Section A — 3-Mark Questions](#section-a--3-mark-questions-15)
- [Section B — 6-Mark Questions](#section-b--6-mark-questions-15)
- [Final Revision Kit](#final-revision-kit)

---

# Quick Learning Map

<img src="images/01_quick_learning_map.png" alt="Quick Learning Map" width="680">

---

# Section A — 3-Mark Questions (15)

## Q1. Differentiate between analog and digital signals. **[3 marks]**

**Answer:** An **analog signal** is continuous in time and amplitude. A **digital signal** represents information using discrete levels, commonly binary `0` and `1`.

| Analog signal | Digital signal |
|---|---|
| Continuous values | Discrete values or levels |
| Can take infinitely many amplitudes within a range | Uses a finite set of permitted levels |
| More directly affected by accumulated noise | Often more resistant to noise because levels can be regenerated |
| Example: microphone voltage | Example: digital computer data |

**Diagram:**

<img src="images/02_a_q1_analog_vs_digital.png" alt="Analog vs Digital Signal" width="620">

**Conclusion:** Analog signals vary continuously, while digital signals represent information with discrete values.

---

## Q2. Convert \((2FA)_{16}\) to decimal. **[3 marks]**

**Answer:** In hexadecimal, `F = 15` and `A = 10`.

Using positional weights:

\[
(2FA)_{16}=2\times16^2+15\times16^1+10\times16^0
\]

\[
=2\times256+15\times16+10\times1
=512+240+10
\]

\[
\boxed{(2FA)_{16}=(762)_{10}}
\]

**Answer: 762 (decimal).**

---

## Q3. Find the 2's complement of `11001100`. **[3 marks]**

**Answer:** The **2's complement** is obtained by inverting every bit and adding `1`.

**Step 1 — Given number:** `11001100`

**Step 2 — 1's complement:** `00110011`

**Step 3 — Add 1:**

```text
  00110011
+ 00000001
-----------
  00110100
```

\[
\boxed{\text{2's complement}=00110100}
\]

---

## Q4. State the absorption laws and prove that \(A+AB=A\). **[3 marks]**

**Answer:** The two **absorption laws** are:

1. \(\boxed{A+AB=A}\)
2. \(\boxed{A(A+B)=A}\)

**Proof:**

\[
A+AB=A(1+B)=A\times1=\boxed{A}
\]

This uses the Boolean identity \(1+B=1\).

**Truth-table verification:**

| A | B | AB | A + AB | A |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 1 |

The columns `A + AB` and `A` are identical; hence the law is verified.

---

## Q5. Define minterm and maxterm. **[3 marks]**

**Answer:**

- **Minterm:** An AND (product) term in which every variable appears exactly once, either complemented or uncomplemented. It is `1` for exactly one input combination. Example: \(A'B\), which is `1` only for \(A=0,B=1\).
- **Maxterm:** An OR (sum) term in which every variable appears exactly once, either complemented or uncomplemented. It is `0` for exactly one input combination. Example: \(A+B'\), which is `0` only for \(A=0,B=1\).

| Minterm | Maxterm |
|---|---|
| Product / AND term | Sum / OR term |
| Represents a row where function is 1 | Represents a row where function is 0 |
| Used in canonical SOP | Used in canonical POS |

---

## Q6. Why are NAND and NOR called universal gates? **[3 marks]**

**Answer:** **NAND and NOR are universal gates** because either gate type alone can construct NOT, AND and OR gates. These operations can be combined to implement any Boolean function.

**Using NAND:**

\[
A'=A\ NAND\ A
\]
\[
AB=(A\ NAND\ B)\ NAND\ (A\ NAND\ B)
\]
\[
A+B=(A\ NAND\ A)\ NAND\ (B\ NAND\ B)
\]

**Using NOR:**

\[
A'=A\ NOR\ A
\]
\[
A+B=(A\ NOR\ B)\ NOR\ (A\ NOR\ B)
\]
\[
AB=(A\ NOR\ A)\ NOR\ (B\ NOR\ B)
\]

**Conclusion:** Any Boolean logic circuit can be implemented using only NAND gates or only NOR gates.

---

## Q7. State the grouping rules for K-map cells. **[3 marks]**

**Answer:** A **Karnaugh map (K-map)** is a graphical method for simplifying Boolean expressions by grouping adjacent cells.

**Rules:**

1. Group sizes must be powers of two: `1, 2, 4, 8, 16, ...`.
2. Groups must be rectangular; diagonal cells are not adjacent.
3. Horizontal and vertical adjacency is allowed. Opposite edges are also adjacent (wrap-around).
4. For SOP simplification, group the required `1` cells; for POS simplification, group the required `0` cells.
5. Make groups as large as possible and cover every required cell. Overlapping groups are permitted when useful.

**Adjacency idea:**

<img src="images/03_a_q7_kmap_adjacency.png" alt="K-map Adjacency and Wrap-Around" width="480">

---

## Q8. Write the Boolean expressions for Sum and \(C_{out}\) of a full adder. **[3 marks]**

**Answer:** A **full adder** adds three one-bit inputs: \(A\), \(B\) and carry input \(C_{in}\).

**Sum:**

\[
\boxed{Sum=A\oplus B\oplus C_{in}}
\]

**Carry output:**

\[
\boxed{C_{out}=AB+AC_{in}+BC_{in}}
\]

Equivalent expression:

\[
C_{out}=AB+C_{in}(A\oplus B)
\]

Here, \(\oplus\) means XOR, `+` means OR, and multiplication means AND.

---

## Q9. Write the Boolean expression for a 2:1 MUX. **[3 marks]**

**Answer:** A **2:1 Multiplexer (MUX)** selects one of two inputs and sends it to one output. It has data inputs \(I_0,I_1\), select line \(S\), and output \(Y\).

\[
\boxed{Y=S'I_0+SI_1}
\]

| S | Output Y |
|---:|---|
| 0 | \(I_0\) |
| 1 | \(I_1\) |

<img src="images/04_a_q9_mux_2_to_1.png" alt="2:1 Multiplexer Block Diagram" width="380">

When \(S=0\), input \(I_0\) is selected; when \(S=1\), input \(I_1\) is selected.

---

## Q10. Differentiate between an encoder and a decoder. **[3 marks]**

**Answer:** An **encoder** converts one of several active input lines into a coded binary output. A **decoder** converts a binary input code into one of several output lines.

| Encoder | Decoder |
|---|---|
| Converts \(2^n\) input lines into \(n\) coded output bits (basic encoder) | Converts \(n\) input bits into up to \(2^n\) output lines |
| Performs coding | Performs decoding |
| Example: 4-to-2 encoder | Example: 2-to-4 decoder |
| Keypad encoding | Memory or device selection |

<img src="images/05_a_q10_encoder_decoder.png" alt="Encoder and Decoder Block Diagrams" width="600">

---

## Q11. Differentiate between a latch and a flip-flop. **[3 marks]**

**Answer:** Both latches and flip-flops are bistable memory elements used to store one bit.

| Latch | Flip-flop |
|---|---|
| Level-sensitive | Edge-triggered |
| Output can respond while enable is active | Output changes in response to the active clock edge |
| Often controlled by an enable signal | Controlled by a clock |
| Simpler storage element | Common in clocked sequential circuits |

**Conclusion:** A latch responds to an active signal level, while a flip-flop responds to a clock transition (edge).

---

## Q12. Find the minimum number of flip-flops required for MOD-6 and MOD-20 counters. **[3 marks]**

**Answer:** For a MOD-\(M\) counter, the minimum number of flip-flops is:

\[
\boxed{n=\lceil\log_2 M\rceil}
\]

**MOD-6:** \(2^2=4<6\), while \(2^3=8\geq6\). Therefore, **3 flip-flops** are required.

**MOD-20:** \(2^4=16<20\), while \(2^5=32\geq20\). Therefore, **5 flip-flops** are required.

| Counter | Minimum flip-flops |
|---|---:|
| MOD-6 | 3 |
| MOD-20 | 5 |

---

## Q13. Define state table and state diagram. **[3 marks]**

**Answer:**

- **State table:** A tabular representation of a sequential circuit showing present state, input, next state and output.
- **State diagram:** A graphical representation of a finite-state machine. Circles represent states; directed arrows represent transitions. Labels show input and, in a Mealy machine, output.

| Present state | Input | Next state | Output |
|---|---:|---|---:|
| A | 0 | A | 0 |
| A | 1 | B | 1 |
| B | 0 | A | 0 |
| B | 1 | B | 1 |

<img src="images/06_a_q13_state_diagram.png" alt="State Diagram" width="460">

---

## Q14. Write the state table of a MOD-4 counter. **[3 marks]**

**Answer:** A **MOD-4 counter** has four distinct states and requires two flip-flops because \(2^2=4\).

Count sequence:

\[
00\rightarrow01\rightarrow10\rightarrow11\rightarrow00
\]

| Present state \(Q_1Q_0\) | Next state \(Q_1^+Q_0^+\) |
|---|---|
| 00 | 01 |
| 01 | 10 |
| 10 | 11 |
| 11 | 00 |

**State diagram:**

<img src="images/07_a_q14_mod4_state_diagram.png" alt="MOD-4 Counter State Diagram" width="420">

The counter repeats after four clock pulses.

---

## Q15. Differentiate between Moore and Mealy models. **[3 marks]**

**Answer:** A **Moore machine** produces outputs based only on the present state. A **Mealy machine** produces outputs based on the present state and current input.

| Moore model | Mealy model |
|---|---|
| Output depends only on present state | Output depends on present state and input |
| \(Z=f(Q)\) | \(Z=f(Q,X)\) |
| Output is associated with states | Output is associated with transitions |
| Output generally changes after a state transition | Output may change when input changes |
| May require more states for equivalent behavior | Often uses fewer states for equivalent behavior |

---

# Section B — 6-Mark Questions (15)

## Q1. Explain positional notation with examples for binary, octal and hexadecimal. Convert \(101.101_2\) to decimal. **[6 marks]**

**Answer:** **Positional notation** is a number representation system in which the value of each digit depends on the digit and its position. Each position has a weight equal to a power of the number-system base (radix).

**General formula:**

\[
N=\sum_i d_i r^i
\]

where \(d_i\) is the digit, \(r\) is the base, and positions right of the radix point have negative powers.

### 1. Binary number system

- Base = 2; digits = 0 and 1.
- Example:

\[
(1011)_2=1(2^3)+0(2^2)+1(2^1)+1(2^0)
=8+0+2+1=\boxed{11_{10}}
\]

### 2. Octal number system

- Base = 8; digits = 0 to 7.
- Example:

\[
(725)_8=7(8^2)+2(8^1)+5(8^0)
=448+16+5=\boxed{469_{10}}
\]

### 3. Hexadecimal number system

- Base = 16; digits = 0 to 9 and A to F.
- A=10, B=11, C=12, D=13, E=14, F=15.
- Example:

\[
(2A)_{16}=2(16^1)+10(16^0)=32+10=\boxed{42_{10}}
\]

### 4. Convert \((101.101)_2\) to decimal

Expand each bit using powers of 2:

\[
(101.101)_2=1(2^2)+0(2^1)+1(2^0)+1(2^{-1})+0(2^{-2})+1(2^{-3})
\]

\[
=4+0+1+0.5+0+0.125
\]

\[
\boxed{(101.101)_2=(5.625)_{10}}
\]

**Positional-weight chart:**

| Position | \(2^2\) | \(2^1\) | \(2^0\) | Point | \(2^{-1}\) | \(2^{-2}\) | \(2^{-3}\) |
|---|---:|---:|---:|---|---:|---:|---:|
| Weight | 4 | 2 | 1 | . | 0.5 | 0.25 | 0.125 |
| Digit | 1 | 0 | 1 | . | 1 | 0 | 1 |

**Conclusion:** Positional notation assigns each digit a weight based on the number-system base and its position.

---

## Q2. Convert \((725)_8\) to decimal and then binary. Also convert \((3AF)_{16}\) to decimal and then binary. **[6 marks]**

**Answer:**

### Part A — Octal to decimal

\[
(725)_8=7(8^2)+2(8^1)+5(8^0)
\]

\[
=7(64)+2(8)+5=448+16+5
\]

\[
\boxed{(725)_8=(469)_{10}}
\]

### Octal to binary

Replace each octal digit with its 3-bit binary equivalent:

| Octal | Binary |
|---:|---|
| 7 | 111 |
| 2 | 010 |
| 5 | 101 |

\[
(725)_8=(111\ 010\ 101)_2
\]

\[
\boxed{(725)_8=(111010101)_2}
\]

### Part B — Hexadecimal to decimal

Given: A=10 and F=15.

\[
(3AF)_{16}=3(16^2)+10(16^1)+15(16^0)
\]

\[
=768+160+15
\]

\[
\boxed{(3AF)_{16}=(943)_{10}}
\]

### Hexadecimal to binary

Replace each hexadecimal digit with its 4-bit equivalent:

| Hex digit | Binary |
|---:|---|
| 3 | 0011 |
| A | 1010 |
| F | 1111 |

\[
(3AF)_{16}=(0011\ 1010\ 1111)_2
\]

Removing leading zeros:

\[
\boxed{(3AF)_{16}=(1110101111)_2}
\]

**Final answers:**

| Original number | Decimal | Binary |
|---|---:|---|
| \((725)_8\) | 469 | 111010101 |
| \((3AF)_{16}\) | 943 | 1110101111 |

---

## Q3. Perform \(10110-00111\) using 2's complement and verify in decimal. Then perform \(0010-0111\) using 4-bit 2's complement and interpret the result. **[6 marks]**

**Answer:** In 2's complement subtraction, take the 2's complement of the subtrahend and add it to the minuend. For fixed-width arithmetic, discard a carry beyond the most significant bit. If there is no carry, the result is negative and is already represented in 2's complement.

### Part A — \(10110-00111\)

**Step 1: Take the 2's complement of `00111`.**

1's complement: `00111 → 11000`.

Add 1:

```text
  11000
+ 00001
-------
  11001
```

**Step 2: Add to the minuend.**

```text
   10110
 + 11001
 --------
  101111
```

Discard the carry beyond five bits:

\[
\boxed{01111_2}
\]

**Step 3: Decimal verification.**

\[
(10110)_2=22,\qquad(00111)_2=7
\]

\[
22-7=15=(01111)_2
\]

### Part B — \(0010-0111\) using 4-bit 2's complement

**Step 1: Take the 2's complement of `0111`.**

1's complement: `1000`; add 1: `1001`.

**Step 2: Add to `0010`.**

```text
  0010
+ 1001
------
  1011
```

There is no carry out. Thus the result is negative; `1011` is its 4-bit 2's complement representation.

**Step 3: Find the magnitude.**

Invert `1011` to get `0100`; add 1 to get `0101`, which is 5.

\[
\boxed{0010-0111=1011_2=-5_{10}}
\]

**Decimal check:** \(2-7=-5\).

| Operation | Binary result | Decimal result |
|---|---|---:|
| \(10110-00111\) | 01111 | +15 |
| \(0010-0111\) | 1011 (4-bit 2's complement) | -5 |

---

## Q4. State and verify both De Morgan's theorems using truth tables. Extend both theorems to three variables. **[6 marks]**

**Answer:** **De Morgan's theorems** describe how complementation changes OR and AND operations.

**First theorem:**

\[
\boxed{(A+B)'=A'B'}
\]

The complement of an OR operation equals the AND of the individual complements.

**Second theorem:**

\[
\boxed{(AB)'=A'+B'}
\]

The complement of an AND operation equals the OR of the individual complements.

### 1. Two-variable verification table

| A | B | \((A+B)'\) | \(A'B'\) | \((AB)'\) | \(A'+B'\) |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 1 | 1 |
| 1 | 0 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 | 0 | 0 |

Each pair of corresponding columns is identical; both theorems are verified.

### 2. Extension to three variables

\[
\boxed{(A+B+C)'=A'B'C'}
\]

\[
\boxed{(ABC)'=A'+B'+C'}
\]

### 3. Three-variable verification table

| A | B | C | \((A+B+C)'\) | \(A'B'C'\) | \((ABC)'\) | \(A'+B'+C'\) |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| 0 | 0 | 1 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 1 | 0 | 0 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 0 | 0 | 1 | 1 |
| 1 | 1 | 1 | 0 | 0 | 0 | 0 |

**Applications:** Boolean simplification, conversion between AND-OR and NAND/NOR circuits, and digital circuit design.

---

## Q5. For \(F(A,B,C)=\Sigma m(0,1,4,5,6,7)\), write canonical SOP and POS expressions and simplify. **[6 marks]**

**Answer:** The function is 1 for minterms 0, 1, 4, 5, 6 and 7. It is 0 for minterms 2 and 3.

### 1. Canonical SOP

| Minterm | Binary ABC | Product term |
|---:|---|---|
| \(m_0\) | 000 | \(A'B'C'\) |
| \(m_1\) | 001 | \(A'B'C\) |
| \(m_4\) | 100 | \(AB'C'\) |
| \(m_5\) | 101 | \(AB'C\) |
| \(m_6\) | 110 | \(ABC'\) |
| \(m_7\) | 111 | \(ABC\) |

\[
\boxed{F=A'B'C'+A'B'C+AB'C'+AB'C+ABC'+ABC}
\]

### 2. Canonical POS

The zero minterms are 2 and 3, so:

\[
F=\Pi M(2,3)
\]

- `010` gives \(M_2=(A+B'+C)\).
- `011` gives \(M_3=(A+B'+C')\).

\[
\boxed{F=(A+B'+C)(A+B'+C')}
\]

### 3. Simplification

Pair the minterms:

\[
(m_0,m_1)\rightarrow A'B'
\]
\[
(m_4,m_5)\rightarrow AB'
\]
\[
(m_6,m_7)\rightarrow AB
\]

Therefore:

\[
F=A'B'+AB'+AB
\]

\[
=B'(A'+A)+AB=B'+AB
\]

Using absorption, \(X'+XY=X'+Y\):

\[
\boxed{F=A+B'}
\]

### 4. Verification table

| A | B | C | Given F | \(A+B'\) |
|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 1 | 1 |
| 0 | 0 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 1 |
| 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 0 | 1 | 1 |
| 1 | 1 | 1 | 1 | 1 |

**Final simplified expression:** \(\boxed{F=A+B'}\).

---

## Q6. Implement AND, OR and NOT gates using only NAND gates. Draw the circuits. **[6 marks]**

**Answer:** A NAND gate produces \(Y=(AB)'\). It is a universal gate because NOT, AND and OR can all be constructed using NAND gates.

### 1. NOT using NAND

Connect both inputs of the NAND gate to A:

\[
\boxed{Y=A\ NAND\ A=A'}
\]

<img src="images/08_b_q6_not_nand.png" alt="NOT Gate using NAND" width="380">

### 2. AND using NAND

First NAND the inputs, then invert that output using another NAND with its inputs joined:

\[
X=(AB)',\qquad Y=(X\cdot X)'=X'=AB
\]

<img src="images/09_b_q6_and_nand.png" alt="AND Gate using NAND" width="490">

### 3. OR using NAND

Using De Morgan's theorem, \(A+B=(A'B')'\).

\[
A'=A\ NAND\ A,\quad B'=B\ NAND\ B
\]

\[
\boxed{Y=A'\ NAND\ B'=A+B}
\]

<img src="images/10_b_q6_or_nand.png" alt="OR Gate using NAND" width="520">

### 4. Summary

| Required gate | NAND-only expression | NAND gates required |
|---|---|---:|
| NOT | \(A\ NAND\ A\) | 1 |
| AND | \((A\ NAND\ B)\ NAND\ (A\ NAND\ B)\) | 2 |
| OR | \((A\ NAND\ A)\ NAND\ (B\ NAND\ B)\) | 3 |

**Conclusion:** NOT, AND and OR can be built entirely from NAND gates; therefore NAND is universal.

---

## Q7. Simplify \(F(A,B,C)=\Sigma m(3,5,6,7)\) using a K-map. **[6 marks]**

**Answer:** Given:

\[
F(A,B,C)=\Sigma m(3,5,6,7)
\]

### 1. Convert minterms to binary

| Minterm | A | B | C |
|---:|---:|---:|---:|
| \(m_3\) | 0 | 1 | 1 |
| \(m_5\) | 1 | 0 | 1 |
| \(m_6\) | 1 | 1 | 0 |
| \(m_7\) | 1 | 1 | 1 |

### 2. Three-variable K-map

Columns use Gray-code order `00, 01, 11, 10`.

| A \ BC | 00 | 01 | 11 | 10 |
|---|---:|---:|---:|---:|
| 0 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 1 | 1 |

### 3. Make pairs

- Pair \(m_3,m_7\): B and C remain 1, giving \(BC\).
- Pair \(m_5,m_7\): A and C remain 1, giving \(AC\).
- Pair \(m_6,m_7\): A and B remain 1, giving \(AB\).

**Grouping guide (the groups overlap at cell \(m_7\)):**

<img src="images/11_b_q7_kmap_3var.png" alt="Three-Variable K-map" width="500">

### 4. Simplified expression

\[
F=BC+AC+AB
\]

\[
\boxed{F=AB+AC+BC}
\]

**Conclusion:** The minimum SOP expression is \(AB+AC+BC\). This is also the carry expression of a full adder.

---

## Q8. Explain the half adder with truth table, Boolean expressions and logic circuit. Explain a full adder using two half adders and one OR gate. **[6 marks]**

**Answer:**

### 1. Half adder

A **half adder** is a combinational circuit that adds two one-bit inputs A and B. It produces Sum and Carry.

**Truth table:**

| A | B | Sum | Carry |
|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 1 |

**Boolean expressions:**

\[
\boxed{Sum=A\oplus B},\qquad\boxed{Carry=AB}
\]

**Logic circuit:**

<img src="images/12_b_q8_half_adder.png" alt="Half Adder Logic Circuit" width="450">

### 2. Full adder using two half adders and one OR gate

A **full adder** adds A, B and carry input \(C_{in}\).

**First half adder:**

\[
S_1=A\oplus B,\qquad C_1=AB
\]

**Second half adder:**

\[
Sum=S_1\oplus C_{in},\qquad C_2=S_1C_{in}
\]

**OR the two carry outputs:**

\[
C_{out}=C_1+C_2
\]

Therefore:

\[
\boxed{Sum=A\oplus B\oplus C_{in}}
\]

\[
\boxed{C_{out}=AB+C_{in}(A\oplus B)}
\]

**Block diagram:**

<img src="images/13_b_q8_full_adder.png" alt="Full Adder using Two Half Adders and OR Gate" width="600">

**Conclusion:** A full adder can be constructed using two half adders and one OR gate.

---

## Q9. Explain the 4:1 MUX with truth table, Boolean expression and working. How can it be built using 2:1 MUXes? **[6 marks]**

**Answer:** A **4:1 multiplexer** selects one of four data inputs and forwards it to one output. It uses two select lines.

Inputs: \(I_0,I_1,I_2,I_3\); select lines: \(S_1,S_0\); output: \(Y\).

### 1. Block diagram

<img src="images/14_b_q9_mux_4_to_1.png" alt="4:1 Multiplexer Block Diagram" width="400">

### 2. Truth table

| \(S_1\) | \(S_0\) | Selected input | Output |
|---:|---:|---|---|
| 0 | 0 | \(I_0\) | \(I_0\) |
| 0 | 1 | \(I_1\) | \(I_1\) |
| 1 | 0 | \(I_2\) | \(I_2\) |
| 1 | 1 | \(I_3\) | \(I_3\) |

### 3. Boolean expression

\[
\boxed{Y=S_1'S_0'I_0+S_1'S_0I_1+S_1S_0'I_2+S_1S_0I_3}
\]

### 4. Working

- `00` selects \(I_0\).
- `01` selects \(I_1\).
- `10` selects \(I_2\).
- `11` selects \(I_3\).

### 5. Construction using three 2:1 MUXes

The first stage uses two MUXes controlled by \(S_0\). The second stage uses one MUX controlled by \(S_1\).

<img src="images/15_b_q9_mux_4_from_2.png" alt="4:1 MUX using Three 2:1 MUXes" width="580">

**Conclusion:** A 4:1 MUX selects one of four inputs using two select lines and can be implemented with three 2:1 MUXes.

---

## Q10. Explain the 4-to-2 encoder with truth table, Boolean expressions and logic circuit. Then explain the 2-to-4 decoder. **[6 marks]**

**Answer:**

### Part A — 4-to-2 Encoder

An **encoder** converts one active input among four input lines into a 2-bit binary code. Assume an active-high basic encoder with exactly one input high at a time.

**Truth table:**

| \(D_3\) | \(D_2\) | \(D_1\) | \(D_0\) | \(Y_1\) | \(Y_0\) |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 1 | 0 | 0 |
| 0 | 0 | 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 0 | 0 | 1 | 1 |

**Boolean expressions:**

\[
\boxed{Y_1=D_2+D_3},\qquad\boxed{Y_0=D_1+D_3}
\]

**Logic circuit:**

<img src="images/16_b_q10_encoder_4_to_2.png" alt="4-to-2 Encoder Logic Circuit" width="430">

A basic encoder does not give an unambiguous code if multiple inputs are active. A priority encoder handles that case.

### Part B — 2-to-4 Decoder

A **decoder** converts a 2-bit binary input into one of four active output lines.

**Truth table:**

| \(A_1\) | \(A_0\) | \(D_0\) | \(D_1\) | \(D_2\) | \(D_3\) |
|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 1 | 0 | 0 | 0 |
| 0 | 1 | 0 | 1 | 0 | 0 |
| 1 | 0 | 0 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

**Boolean expressions:**

\[
D_0=A_1'A_0',\quad D_1=A_1'A_0
\]
\[
D_2=A_1A_0',\quad D_3=A_1A_0
\]

**Block diagram:**

<img src="images/17_b_q10_decoder_2_to_4.png" alt="2-to-4 Decoder Block Diagram" width="430">

**Conclusion:** An encoder converts active input lines into a binary code; a decoder converts a binary code into an active output line.

---

## Q11. Explain SR, JK, D and T flip-flops with characteristic tables and characteristic equations. **[6 marks]**

**Answer:** A **flip-flop** is a bistable sequential circuit that stores one bit. Its output changes in response to the active clock edge.

### 1. SR flip-flop

Inputs: Set S and Reset R. The following table assumes an active-high SR flip-flop.

| S | R | \(Q(t+1)\) | Operation |
|---:|---:|---|---|
| 0 | 0 | \(Q(t)\) | Hold |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | Invalid | Not permitted |

Characteristic equation for valid input combinations:

\[
\boxed{Q(t+1)=S+R'Q(t)}
\]

### 2. JK flip-flop

| J | K | \(Q(t+1)\) | Operation |
|---:|---:|---|---|
| 0 | 0 | \(Q(t)\) | Hold |
| 0 | 1 | 0 | Reset |
| 1 | 0 | 1 | Set |
| 1 | 1 | \(Q'(t)\) | Toggle |

\[
\boxed{Q(t+1)=JQ'(t)+K'Q(t)}
\]

### 3. D flip-flop

| D | \(Q(t+1)\) | Operation |
|---:|---:|---|
| 0 | 0 | Store 0 |
| 1 | 1 | Store 1 |

\[
\boxed{Q(t+1)=D}
\]

### 4. T flip-flop

| T | \(Q(t+1)\) | Operation |
|---:|---|---|
| 0 | \(Q(t)\) | Hold |
| 1 | \(Q'(t)\) | Toggle |

\[
\boxed{Q(t+1)=T\oplus Q(t)}
\]

### 5. Comparison

| Flip-flop | Inputs | Main operation | Characteristic equation |
|---|---|---|---|
| SR | S, R | Set, reset, hold | \(Q^+=S+R'Q\), valid inputs only |
| JK | J, K | Set, reset, hold, toggle | \(Q^+=JQ'+K'Q\) |
| D | D | Stores input bit | \(Q^+=D\) |
| T | T | Toggles when T=1 | \(Q^+=T\oplus Q\) |

**Note:** Active-low NAND-based SR latches use a different input convention.

---

## Q12. Explain SISO, SIPO, PISO and PIPO shift registers with block diagrams. Explain the operations of a universal shift register. **[6 marks]**

**Answer:** A **shift register** is a sequential circuit made from flip-flops connected in a chain. It stores binary data and shifts data left or right when clock pulses are applied.

### 1. SISO — Serial-In Serial-Out

Data enters one bit at a time and leaves one bit at a time.

<img src="images/18_b_q12_siso.png" alt="SISO Shift Register" width="600">

### 2. SIPO — Serial-In Parallel-Out

Data enters serially; outputs are available simultaneously from all flip-flops.

<img src="images/19_b_q12_sipo.png" alt="SIPO Shift Register" width="580">

### 3. PISO — Parallel-In Serial-Out

Multiple bits are loaded at once and shifted out one bit at a time.

<img src="images/20_b_q12_piso.png" alt="PISO Shift Register" width="480">

### 4. PIPO — Parallel-In Parallel-Out

Multiple bits are loaded simultaneously and appear simultaneously at the outputs.

<img src="images/21_b_q12_pipo.png" alt="PIPO Shift Register" width="460">

### 5. Universal shift register

A **universal shift register** supports four operations: hold, shift right, shift left and parallel load. A common control convention is:

| \(S_1\) | \(S_0\) | Operation |
|---:|---:|---|
| 0 | 0 | Hold |
| 0 | 1 | Shift right |
| 1 | 0 | Shift left |
| 1 | 1 | Parallel load |

The control coding can vary by IC or design; the table shows one common convention.

<img src="images/22_b_q12_universal_sr.png" alt="Universal Shift Register" width="520">

**Applications:** Temporary data storage, serial-to-parallel conversion, parallel-to-serial conversion and digital data transfer.

---

## Q13. Explain up, down and up/down counters with 3-bit sequences. Find the flip-flops for MOD-5, MOD-12 and MOD-32 counters, and output frequency of a 4-bit counter driven by a 32 kHz clock. **[6 marks]**

**Answer:** A **counter** is a sequential circuit that changes its binary state in a fixed sequence in response to clock pulses.

### 1. Up counter

An up counter increments its binary value by one for each active clock pulse.

\[
000\rightarrow001\rightarrow010\rightarrow011
\]
\[
\rightarrow100\rightarrow101\rightarrow110\rightarrow111\rightarrow000
\]

### 2. Down counter

A down counter decrements its binary value by one for each active clock pulse.

\[
111\rightarrow110\rightarrow101\rightarrow100
\]
\[
\rightarrow011\rightarrow010\rightarrow001\rightarrow000\rightarrow111
\]

### 3. Up/down counter

An up/down counter can count in either direction. A direction-control input selects incrementing or decrementing.

| Direction control | Operation |
|---|---|
| UP | Increment count |
| DOWN | Decrement count |

<img src="images/23_b_q13_up_down_counter.png" alt="Up/Down Counter Block Diagram" width="450">

### 4. Number of flip-flops

For a MOD-\(M\) counter:

\[
\boxed{n=\lceil\log_2 M\rceil}
\]

- **MOD-5:** \(2^2=4<5\), \(2^3=8\geq5\) → **3 flip-flops**.
- **MOD-12:** \(2^3=8<12\), \(2^4=16\geq12\) → **4 flip-flops**.
- **MOD-32:** \(2^5=32\) → **5 flip-flops**.

### 5. Output frequency of a 4-bit counter

A 4-bit binary counter divides the input clock by \(2^4=16\) at its most significant flip-flop output.

Given:

\[
f_{clock}=32\text{ kHz}
\]

\[
f_{out}=\frac{f_{clock}}{2^n}=\frac{32,000}{16}
\]

\[
\boxed{f_{out}=2,000\text{ Hz}=2\text{ kHz}}
\]

**Final results:**

| Counter | Flip-flops required |
|---|---:|
| MOD-5 | 3 |
| MOD-12 | 4 |
| MOD-32 | 5 |

**Conclusion:** Up counters increment, down counters decrement and up/down counters support both directions. The required number of flip-flops depends on the number of states.

---

## Q14. Draw the state diagram for the given state table. Starting in A, find the sequence of states and outputs for input sequence 1, 1, 0, 1. **[6 marks]**

**Answer:** Given state table:

| Present state | Input | Next state | Output |
|---|---:|---|---:|
| A | 0 | A | 0 |
| A | 1 | B | 1 |
| B | 0 | A | 0 |
| B | 1 | B | 1 |

### 1. State diagram

Each transition is labelled as `Input / Output`.

<img src="images/24_b_q14_state_diagram.png" alt="State Diagram for Input Sequence" width="460">

### 2. Trace the input sequence

Given input sequence: `1, 1, 0, 1`. Initial state: A.

| Step | Present state | Input | Next state | Output |
|---:|---|---:|---|---:|
| Initial | A | — | A | — |
| 1 | A | 1 | B | 1 |
| 2 | B | 1 | B | 1 |
| 3 | B | 0 | A | 0 |
| 4 | A | 1 | B | 1 |

**State sequence:**

\[
\boxed{A\rightarrow B\rightarrow B\rightarrow A\rightarrow B}
\]

**Output sequence:**

\[
\boxed{1,\ 1,\ 0,\ 1}
\]

**Conclusion:** Starting from A and applying inputs `1, 1, 0, 1`, the machine visits B, B, A and B, and produces outputs `1, 1, 0, 1`. The output equals the current input in this particular state table; the output is written on transitions, making it a Mealy-style table.

---

## Q15. Explain Moore and Mealy models of a finite state machine with output formulas and a comparison table. **[6 marks]**

**Answer:** A **Finite State Machine (FSM)** is a sequential model with a finite number of states. It changes state based on its present state and input and produces an output. The two common models are Moore and Mealy.

### 1. Moore model

In a **Moore machine**, the output depends only on the present state.

**Output equation:**

\[
\boxed{Z=f(Q)}
\]

**Next-state equation:**

\[
\boxed{Q^+=g(Q,X)}
\]

where Q is present state, Q+ is next state, X is input, and Z is output.

<img src="images/25_b_q15_moore_model.png" alt="Moore Machine Architecture" width="650">

The output is associated with each state and generally changes when the machine enters a different state.

### 2. Mealy model

In a **Mealy machine**, the output depends on both the present state and current input.

**Output equation:**

\[
\boxed{Z=f(Q,X)}
\]

**Next-state equation:**

\[
\boxed{Q^+=g(Q,X)}
\]

<img src="images/26_b_q15_mealy_model.png" alt="Mealy Machine Architecture" width="650">

The output is associated with transitions and can respond to a change in input, subject to circuit delay.

### 3. Comparison table

| Basis | Moore machine | Mealy machine |
|---|---|---|
| Output depends on | Present state only | Present state and input |
| Output equation | \(Z=f(Q)\) | \(Z=f(Q,X)\) |
| Output association | States | Transitions |
| Output response | Usually changes after a state transition | May change when input changes |
| Number of states | May require more states for equivalent behavior | Often uses fewer states for equivalent behavior |
| Output stability | Often easier to keep stable between clock edges | Input changes can affect output between clock edges |

### 4. State-diagram notation

- **Moore:** State labels include the output, for example `A / 0`.
- **Mealy:** Transition labels include input/output, for example `1 / 1`.

**Applications:** Moore machines are useful when outputs should be associated with stable controller states. Mealy machines are useful when outputs need to respond to input changes without waiting for a separate state change.

**Conclusion:** The main difference is output dependency: Moore uses only the present state, whereas Mealy uses the present state and current input.

---

# Final Revision Kit

## A. Important Definitions

| Term | Short definition |
|---|---|
| Analog signal | Continuous signal in time and amplitude |
| Digital signal | Signal represented by discrete levels |
| Radix | Base of a number system |
| 1's complement | Invert every binary bit |
| 2's complement | 1's complement plus 1 |
| Minterm | Product term containing each variable once |
| Maxterm | Sum term containing each variable once |
| Universal gate | Gate type that alone can implement any Boolean function |
| K-map | Graphical method for Boolean simplification |
| Half adder | Adds two one-bit inputs |
| Full adder | Adds A, B and carry input |
| Multiplexer | Selects one of many inputs |
| Encoder | Converts active input line into a binary code |
| Decoder | Converts binary input into an active output line |
| Latch | Level-sensitive one-bit storage element |
| Flip-flop | Edge-triggered one-bit storage element |
| Shift register | Chain of flip-flops that stores and shifts data |
| Counter | Sequential circuit that follows a counting sequence |
| State table | Tabular description of state transitions and outputs |
| State diagram | Graphical representation of state transitions |
| Moore machine | FSM whose output depends only on state |
| Mealy machine | FSM whose output depends on state and input |

## B. Important Boolean Laws

| Law | Expression |
|---|---|
| Identity OR | \(A+0=A\) |
| Identity AND | \(A\cdot1=A\) |
| Null OR | \(A+1=1\) |
| Null AND | \(A\cdot0=0\) |
| Idempotent OR | \(A+A=A\) |
| Idempotent AND | \(AA=A\) |
| Complement OR | \(A+A'=1\) |
| Complement AND | \(AA'=0\) |
| Involution | \((A')'=A\) |
| Absorption | \(A+AB=A\) |
| Absorption | \(A(A+B)=A\) |
| De Morgan 1 | \((A+B)'=A'B'\) |
| De Morgan 2 | \((AB)'=A'+B'\) |

## C. Important Formulas

| Topic | Formula |
|---|---|
| Positional notation | \(N=\sum_i d_i r^i\) |
| 2's complement | Invert bits, then add 1 |
| MOD-M counter flip-flops | \(n=\lceil\log_2 M\rceil\) |
| Counter frequency division | \(f_{out}=f_{in}/2^n\) at the nth stage output |
| Half adder Sum | \(S=A\oplus B\) |
| Half adder Carry | \(C=AB\) |
| Full adder Sum | \(S=A\oplus B\oplus C_{in}\) |
| Full adder Carry | \(C_{out}=AB+AC_{in}+BC_{in}\) |
| 2:1 MUX | \(Y=S'I_0+SI_1\) |
| 4:1 MUX | \(Y=S_1'S_0'I_0+S_1'S_0I_1+S_1S_0'I_2+S_1S_0I_3\) |
| Moore output | \(Z=f(Q)\) |
| Mealy output | \(Z=f(Q,X)\) |

## D. Basic Logic-Gate Truth Table

| A | B | AND | OR | NAND | NOR | XOR | XNOR |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 1 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 | 1 |

## E. Flip-Flop Quick Reference

| Flip-flop | Inputs | Main operation | Characteristic equation |
|---|---|---|---|
| SR | S, R | Set / Reset / Hold; `11` invalid for active-high SR | \(Q^+=S+R'Q\), valid inputs only |
| JK | J, K | Set / Reset / Hold / Toggle | \(Q^+=JQ'+K'Q\) |
| D | D | Next state equals D | \(Q^+=D\) |
| T | T | Toggle when T=1 | \(Q^+=T\oplus Q\) |

## F. Counter Quick Reference

| Counter | Required flip-flops | Available binary states |
|---|---:|---:|
| MOD-4 | 2 | 4 |
| MOD-5 | 3 | 8 |
| MOD-6 | 3 | 8 |
| MOD-12 | 4 | 16 |
| MOD-20 | 5 | 32 |
| MOD-32 | 5 | 32 |

A MOD-M counter uses M states out of the \(2^n\) states available from its n flip-flops.

## G. Diagram and Circuit Practice Index

| Question | Topic | Diagram to practise |
|---|---|---|
| A1 | Analog vs digital | Continuous waveform vs digital levels |
| A7 | K-map | Adjacency and wrap-around |
| A9 | 2:1 MUX | Two inputs, select and output |
| A10 | Encoder/decoder | Input/output block diagrams |
| A13 | FSM | State table and state diagram |
| A14 | MOD-4 counter | Four-state loop |
| B4 | De Morgan's theorems | Truth tables |
| B6 | NAND universal gate | NOT, AND and OR using NAND |
| B7 | K-map simplification | 3-variable K-map groups |
| B8 | Adders | Half adder and full adder construction |
| B9 | 4:1 MUX | Three 2:1 MUX stages |
| B10 | Encoder/decoder | 4-to-2 and 2-to-4 logic |
| B12 | Shift registers | SISO, SIPO, PISO, PIPO and universal |
| B13 | Counters | Up/down sequences and divider |
| B14 | FSM | State diagram with input/output labels |
| B15 | Moore/Mealy | Architecture and state notation |

## H. Common Examination Mistakes to Avoid

1. Forgetting that hexadecimal `A=10`, `B=11`, ..., `F=15`.
2. Using the wrong positional weight when converting a fractional binary number.
3. Finding only the 1's complement when the question asks for 2's complement.
4. Keeping the final carry in fixed-width 2's complement subtraction.
5. Interpreting a no-carry 2's complement subtraction result as positive; it is negative in this method.
6. Grouping diagonal cells in a K-map; diagonal adjacency is not allowed.
7. Using K-map groups that are not powers of two.
8. Forgetting K-map wrap-around adjacency.
9. Confusing minterms (SOP, rows where output is 1) with maxterms (POS, rows where output is 0).
10. Writing OR where XOR is required; they are different operations.
11. Forgetting the carry input in a full-adder equation.
12. Confusing encoder and decoder directions.
13. Treating a latch as edge-triggered; a latch is level-sensitive.
14. Forgetting the invalid `S=R=1` condition for a basic active-high SR flip-flop.
15. Using the wrong number of flip-flops for a MOD counter; use \(2^n\geq M\).
16. Forgetting that a 4-bit binary counter's MSB output divides the clock by 16.
17. Omitting input/output labels from a Mealy state diagram.
18. Labelling Moore outputs on transitions instead of associating them with states.

## I. Last-Minute Revision Checklist

- [ ] Differentiate analog and digital signals.
- [ ] Practise hexadecimal-to-decimal conversion.
- [ ] Find 1's and 2's complements.
- [ ] Memorize absorption and De Morgan's laws.
- [ ] Define minterms and maxterms.
- [ ] Explain why NAND and NOR are universal.
- [ ] Memorize K-map grouping rules.
- [ ] Write half-adder and full-adder equations.
- [ ] Write 2:1 and 4:1 MUX equations.
- [ ] Differentiate encoder and decoder.
- [ ] Differentiate latch and flip-flop.
- [ ] Calculate flip-flops for MOD counters.
- [ ] Draw the MOD-4 state table and state diagram.
- [ ] Convert binary, octal and hexadecimal numbers.
- [ ] Perform positive and negative 2's complement subtraction.
- [ ] Verify De Morgan's laws using truth tables.
- [ ] Simplify Boolean functions using K-maps.
- [ ] Draw NAND-only NOT, AND and OR circuits.
- [ ] Explain all four shift-register types.
- [ ] Memorize SR, JK, D and T characteristic tables.
- [ ] Practise up, down and up/down sequences.
- [ ] Calculate counter output frequency.
- [ ] Trace a state machine for an input sequence.
- [ ] Compare Moore and Mealy models.

---

# 📝 Exam Writing Strategy

### For a 3-mark answer

1. Begin with a direct definition.
2. Include two or three key points or a small truth table.
3. Add a short example or formula wherever useful.

### For a 6-mark answer

1. Write the definition and purpose.
2. Explain the working step by step.
3. Include a neat, labelled truth table, K-map, circuit or state diagram.
4. Show all calculation steps for numerical questions.
5. Finish with the final expression or conclusion.

### How to draw circuits neatly

- Use standard gate symbols where possible.
- Label every input and output.
- Mark select lines and clock inputs clearly.
- Use arrows to show signal flow.
- Keep truth-table variable order consistent with the expression.
- For K-maps, write Gray-code order `00, 01, 11, 10`.

> **Final reminder:** Practise number conversions, 2's complement arithmetic, De Morgan truth tables, K-map simplification, adder circuits, multiplexer construction, flip-flop tables and counter/state-machine diagrams.
