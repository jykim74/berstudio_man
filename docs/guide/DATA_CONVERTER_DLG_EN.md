---
title: "BERStudio Data Converter - Hex, Base64, Base64URL, URL, String"
description: "Convert data between Hex, String, Base64, URL encoding, and Base64URL with the BERStudio Data Converter."
---

# Data Converter

The **Data Converter** converts data between Hex, String, Base64, URL, and Base64URL. Open it from **Tool > Data Converter**.

![BERStudio Data Converter dialog with input format, conversion format, and output tabs](../images/data_convert_dlg.png)

*Figure 1. Data Converter dialog.*

## What It Does

The same bytes can be written in many ways. For example, the text `ABC` is `414243` in Hex and `QUJD` in Base64. The **Data Converter** changes one representation into another. It is useful when one tool gives you Base64 and another tool needs Hex.

## Controls

| Control | Description |
| --- | --- |
| Read File | Loads a file into the input as Hex. |
| Input format | **String**, **Hex**, **Base64**, **URL**, or **Base64URL**. |
| Input / Len | Source data and its length. |
| Conversion | Converts the input to the selected output format. |
| Conversion Format | Output format. |
| Show printable text | For String output, shows only printable characters. |
| Export | Saves the converted bytes to a file. |
| ⬆ | Moves the output to the input for another conversion. |
| Output / Hex Dump | Converted text, or a hex dump of the bytes. |
| Clear / Close | Clears a field or closes the dialog. |

## How to Convert

1. Enter the data or select **Read File**.
2. Select the input format.
3. Select the **Conversion Format**.
4. Select **Conversion**.

## Example

**Convert text to Hex**

1. Select **Tool > Data Converter**.
2. Select **String** as the input format and enter `ABC`.
3. Select **Hex** in **Conversion Format**.
4. Select **Conversion**. The output is `414243`.

**Convert Base64 to text**

1. Select **Base64** and enter `SGVsbG8=`.
2. Select **String** and **Conversion**. The output is `Hello`.

## Tips and Troubleshooting

- Use the **Hex Dump** tab to see bytes that are not printable.
- Select **⬆** to chain conversions, for example Base64 → Hex → String.
- **URL** format encodes special characters, for example a space becomes `%20`.
- Files larger than 1 MB cannot be loaded with **Read File**.

## Related Guides

- [Decode BER](DECODE_DATA_DLG_EN.md)
- [Number Converter](NUM_CONVERTER_DLG_EN.md)
- [Binary View](BIN_VIEW_DLG_EN.md)
