# 4-Bit Comparator using Verilog HDL

## Description

A 4-bit Comparator is a combinational logic circuit used to compare two 4-bit binary numbers.

In this project, two 4-bit inputs, `A` and `B`, are compared. The circuit determines whether:

* A is greater than B
* A is equal to B
* A is less than B

The comparator has two 4-bit inputs and three 1-bit outputs.

## Project Structure

```text id="x4z7qk"
4-bit-comparator/
│
├── README.md
├── comparator_4bit.v
├── comparator_4bit_tb.v
└── simulation/
    ├── output.vcd
    └── output.txt
```

## Inputs

| Signal |  Width | Description          |
| ------ | -----: | -------------------- |
| `A`    | 4 bits | First binary number  |
| `B`    | 4 bits | Second binary number |

## Outputs

| Signal        | Width | Description     |
| ------------- | ----: | --------------- |
| `A_greater_B` | 1 bit | HIGH when A > B |
| `A_equal_B`   | 1 bit | HIGH when A = B |
| `A_less_B`    | 1 bit | HIGH when A < B |

## Working

The comparator compares the two 4-bit binary numbers.

For example:

```text id="nq3i2y"
A = 1010  (10)
B = 0110  (6)
```

Since 10 is greater than 6:

```text id="6o8f9m"
A_greater_B = 1
A_equal_B   = 0
A_less_B    = 0
```

Another example:

```text id="c8o2zi"
A = 0101  (5)
B = 0101  (5)
```

Since both numbers are equal:

```text id="9c1qyf"
A_greater_B = 0
A_equal_B   = 1
A_less_B    = 0
```

## Truth Table

| A compared with B | A_greater_B | A_equal_B | A_less_B |
| ----------------- | ----------: | --------: | -------: |
| A > B             |           1 |         0 |        0 |
| A = B             |           0 |         1 |        0 |
| A < B             |           0 |         0 |        1 |

## Example Comparisons

| A    | B    | Decimal A | Decimal B | Result |
| ---- | ---- | --------: | --------: | ------ |
| 1010 | 0110 |        10 |         6 | A > B  |
| 0101 | 0101 |         5 |         5 | A = B  |
| 0011 | 1000 |         3 |         8 | A < B  |
| 1111 | 0001 |        15 |         1 | A > B  |

## Simulation

The testbench checks different combinations of 4-bit numbers.

The simulation verifies all three possible conditions:

```text id="3c8v4y"
A > B
A = B
A < B
```

The readable simulation output is stored in:

```text id="x8s9c3"
simulation/output.txt
```
The waveform file is stored in:
```text id="h7e2nw"
simulation/output.vcd
```
## Tools Used
* Verilog HDL
* Icarus Verilog
* GTKWave
* GitHub
## Conclusion
The 4-bit Comparator was successfully designed and simulated using Verilog HDL. The simulation verifies whether one 4-bit binary number is greater than, equal to, or less than another 4-bit binary number.
