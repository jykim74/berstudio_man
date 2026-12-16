---
title: "BERStudio Number Converter - Binary, Decimal, Hex"
description: "Convert numbers between binary, decimal, and hexadecimal with the BERStudio Number Converter."
---

# Number Converter

The **Number Converter** converts a number between binary, decimal, and hexadecimal. Open it from **Tool > Num Converter**.

![BERStudio Number Converter dialog with Binary, Decimal, and Hex results](../images/num_convert_dlg.png)

*Figure 1. Number Converter dialog.*

## What It Does

ASN.1 headers and values are often easier to understand in one number system than another. For example, the tag byte `0x30` is `00110000` in binary, which shows the class bits, the constructed bit, and the tag number. The **Number Converter** shows the same number in binary, decimal, and hexadecimal at the same time.

## Controls

| Control | Description |
| --- | --- |
| Number Type | Input type: **Bit**, **Decimal**, or **Hex**. |
| Input | The number to convert. |
| Binary / Decimal / Hex | Converted values and their lengths. |
| ⬆ | Copies that value to the input and changes the input type. |
| Clear | Clears the input or the results. |
| Close | Closes the dialog. |

## How to Convert

1. Select the **Number Type**.
2. Enter a number. The results update as you type.

| Type | Valid input | Example |
| --- | --- | --- |
| Bit | `0`, `1` | `101101` |
| Decimal | `0`–`9`, optional `-` | `45` |
| Hex | `0`–`9`, `A`–`F` | `2D` |

## Example

**Check the bits of a SEQUENCE tag**

1. Select **Tool > Num Converter**.
2. Select **Hex** and enter `30`.
3. **Binary** shows `00110000`. The first two bits (`00`) mean Universal class, the third bit (`1`) means constructed, and the last five bits (`10000` = 16) mean SEQUENCE.
4. **Decimal** shows `48`.

## Tips and Troubleshooting

- Results update while you type. There is no Convert button.
- Use **⬆** to use a result as the new input.
- An invalid digit (for example `G` in Hex) shows a warning.

## Related Guides

- [Data Converter](DATA_CONVERTER_DLG_EN.md)
- [BN Calculator](BN_CALC_DLG_EN.md)
- [Make BER](MAKE_BER_DLG_EN.md)
