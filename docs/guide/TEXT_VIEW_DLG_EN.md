---
title: "BERStudio Text View - ASN.1 and TTLV Text Dump"
description: "View ASN.1 BER or KMIP TTLV data as an indented text listing or hex dump with BERStudio Text View."
---

# Text View

The **Text View** dialog shows BER or KMIP TTLV data as an indented text listing. Open it from **Tool > Text View** or from the tree context menu.

![BERStudio Text View dialog showing an ASN.1 listing with offset, depth, length, tag, and value](../images/text_view_dlg.png)

*Figure 1. Text View dialog.*

## What It Does

**Text View** prints the ASN.1 structure as plain text, like the `dumpasn1` tool. Each line shows the offset, depth, length, and the type and value. It is useful to copy the structure into a document or to print it.

## Controls

| Control | Description |
| --- | --- |
| Find | Loads a file. TTLV data is detected automatically. |
| String View | Shows decoded values in an indented layout. |
| Hex View | Shows the structure with its hex bytes. |
| View Information | Adds printable text next to the bytes (Hex View only). |
| Print / Print Preview | Prints the listing. |
| Close | Closes the dialog. |

## Example

**Print the structure of a certificate**

1. Open the certificate in the main window.
2. Select **Tool > Text View**.
3. Keep **String View** selected to see types and values.
4. Select **Print Preview** to check the layout, then **Print**.

## Tips and Troubleshooting

- Use **Hex View** with **View Information** to see bytes and printable text.
- TTLV data is detected automatically.
- You can drag a file onto the dialog.

## Related Guides

- [Binary View](BIN_VIEW_DLG_EN.md)
- [Main Window](MAINWINDOW_EN.md)
