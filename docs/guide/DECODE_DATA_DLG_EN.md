---
title: "BERStudio Decode BER - Decode Hex, Base64, PEM ASN.1 Data"
description: "Decode ASN.1 BER/DER data from Hex, Base64, PEM, or Base64URL text with the BERStudio Decode BER dialog."
---

# Decode BER

The **Decode BER** dialog decodes BER data entered as text and shows it in the main window. Open it from **Tool > Decode BER**.

![BERStudio Decode BER dialog with a PEM certificate entered in Base64 format](../images/decode_dlg.png)

*Figure 1. Decoding a PEM certificate.*

## What It Does

Sometimes you do not have a file, only text: a Base64 string from a log, a PEM block from an email, or Hex bytes from a debugger. **Decode BER** turns that text back into bytes and shows the ASN.1 structure in the main window.

- **Hex**: two characters per byte, for example `3003020101`.
- **Base64**: standard Base64 text. A PEM block (`-----BEGIN CERTIFICATE-----`) is also accepted.
- **Base64URL**: URL-safe Base64 that uses `-` and `_` (used in JWT and ACME).

## Controls

| Control | Description |
| --- | --- |
| Hex / Base64 / Base64URL | Format of the input text. PEM text is accepted as Base64. |
| Find | Loads a file into the input area. |
| Len | Data length in bytes. |
| Input area | Enter or paste the encoded data. |
| Clear | Clears the input. |
| Decode | Decodes the data and shows it in the main window. |
| Close | Closes the dialog. |

## How to Decode

1. Select the input format.
2. Paste the data, select **Find**, or drag a file onto the dialog.
3. Select **Decode**.

If the text does not match the selected format, an error is shown.

## Example

**Decode a small INTEGER**

1. Select **Tool > Decode BER**.
2. Select **Hex**.
3. Enter `020101`.
4. Select **Decode**. The main window shows `Integer 1`.

**Decode a PEM certificate**

1. Copy the whole PEM block, including the `BEGIN` and `END` lines.
2. Select **Base64** and paste it.
3. Check that **Len** shows a value (for example `971`).
4. Select **Decode**.

## Tips and Troubleshooting

- "Format error" usually means the selected format is wrong. Try **Base64** instead of **Hex**, or the other way around.
- Spaces and line breaks in the input are ignored.
- You can drag a file onto the dialog to load it.

## Related Guides

- [Main Window](MAINWINDOW_EN.md)
- [Data Converter](DATA_CONVERTER_DLG_EN.md)
- [BER Check](BER_CHECK_DLG_EN.md)
