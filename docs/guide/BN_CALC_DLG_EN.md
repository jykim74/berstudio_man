---
title: "BERStudio BN Calculator - Big Number, Modular, and GF(2^m) Arithmetic"
description: "Calculate with big integers, modular arithmetic, and GF(2^m), and generate or test primes with the BERStudio BN Calculator."
---

# BN Calculator

The **BN Calculator** performs big-number calculations. Open it from **Cryptography > BN Calculator**.

![BERStudio BN Calculator dialog with A, B, M operands, operation buttons, and result](../images/bn_calc_dlg.png)

*Figure 1. BN Calculator dialog.*

## What It Does

Public key algorithms use very large integers (for example, 2048-bit RSA numbers). Normal calculators cannot handle them. The **BN Calculator** does math on big numbers. Use it to check RSA values, test modular arithmetic, or learn how algorithms work.

- **Number**: normal integer math.
- **Modular**: math modulo **M**, for example `A ^ B mod M`.
- **GF2m**: math in a binary field, used by some elliptic curves.

## Controls

| Control | Description |
| --- | --- |
| Numeric type | **Binary**, **Decimal**, or **Hex**. |
| Base Group | **Number**, **Modular**, or **GF2m** arithmetic. |
| A / B / M | Operands and modulus. **+1**, **-1**, **Copy**, **Paste**, **C** edit the value. |
| Bits / GenPrime / IsPrime | Generates a prime of the given size or tests a value. |
| Operation buttons | `A + B`, `A - B`, `A * B`, `A / B`, `A % B`, `A ^ B`, `A ^ 2`, `√ A`, `A^-1`, `GCD(A,B)`, `A and B`, `A or B`, `A xor B`, `A comp`, `A <<`, `A >>`. |
| Result | The result. **Send to A/B/M** reuses it. |
| Timer / Sum / Auto sum | Run time of the operation and the total. |
| Clear All / Close | Clears all fields or closes the dialog. |

## How to Calculate

1. Select the **Numeric type** and **Base Group**.
2. Enter **A**, **B**, and **M** if needed.
3. Select an operation button.

## Example

**Calculate 3^5 mod 7**

1. Select **Cryptography > BN Calculator**.
2. Select **Decimal** and **Modular**.
3. Enter `3` in **A**, `5` in **B**, and `7` in **M**.
4. Select **A ^ B**. **Result** shows `5` (243 mod 7).

**Generate a 512-bit prime**

1. Select `512` in **Bits** next to **A**.
2. Select **GenPrime**. **IsPrime** confirms it.

## Tips and Troubleshooting

- Use **Send to A/B/M** to reuse a result.
- Division by zero or an invalid inverse shows an error.
- **Timer** shows how long the operation took, which is useful for performance tests.

## Related Guides

- [Number Converter](NUM_CONVERTER_DLG_EN.md)
- [Make PrivateKey](MAKE_PRI_KEY_DLG_EN.md)
