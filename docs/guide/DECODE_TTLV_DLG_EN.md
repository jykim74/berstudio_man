---
title: "BERStudio Decode TTLV - Decode KMIP TTLV Messages"
description: "Decode KMIP TTLV (Tag-Type-Length-Value) data from Hex or Base64 and view it as a tree in BERStudio."
---

# Decode TTLV

The **Decode TTLV** dialog decodes KMIP TTLV data and shows it in the main window. Open it from **KMIP > Decode TTLV**.

![BERStudio Decode TTLV dialog with Hex and Base64 options and the input area](../images/decode_ttlv_dlg.png)

*Figure 1. Decode TTLV dialog.*

## What It Does

KMIP messages are binary TTLV data. When you capture them from a network log or a server, you usually get Hex or Base64 text. **Decode TTLV** turns that text into a tree in the main window so you can read each tag and value.

## Controls

| Control | Description |
| --- | --- |
| Hex / Base64 | Format of the input text. |
| Find | Loads a TTLV file. |
| Input area | TTLV data. |
| Decode | Shows the data in the [TTLV View](TTLV_MAINWINDOW_EN.md). |
| Clear / Close | Clears the input or closes the dialog. |

## How to Decode

1. Select **Hex** or **Base64**.
2. Paste the data or select **Find**.
3. Select **Decode**.

## Example

**Decode a captured KMIP message**

1. Select **KMIP > Decode TTLV**.
2. Select **Hex** and paste the message (it starts with `42` because KMIP tags start with `42`).
3. Select **Decode**. The [TTLV View](TTLV_MAINWINDOW_EN.md) opens with the message tree.

## Tips and Troubleshooting

- "The data is not TTLV format" means the data is not a valid KMIP message, or the input format is wrong.
- Use **Find** to load a binary `.ttlv` or `.bin` file.

## Related Guides

- [TTLV View](TTLV_MAINWINDOW_EN.md)
- [TTLV Client](TTLV_CLIENT_DLG_EN.md)
