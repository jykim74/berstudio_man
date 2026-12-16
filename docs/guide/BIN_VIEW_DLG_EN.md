---
title: "BERStudio Binary View - View Data as Hex Dump, Base64, or PEM"
description: "View binary data as a hex dump, raw hex, Base64, or PEM in BERStudio Binary View, and print it."
---

# Binary View

The **Binary View** dialog shows binary data as Base64, PEM, a hex dump, or raw hex. Open it from **Tool > Binary View** or from the tree context menu.

![BERStudio Binary View dialog showing data as Base64 text](../images/bin_view_dlg.png)

*Figure 1. Binary View dialog.*

## What It Does

**Binary View** shows bytes in the form you need: Base64 to paste into text, PEM to save as a key or certificate file, or a hex dump to check each byte. You can open it from the tree context menu to view the value of one node.

## Controls

| Control | Description |
| --- | --- |
| Find | Loads a file. You can also drag a file onto the dialog. |
| Base64 | Shows Base64 text. |
| PEM / PEM type | Adds `BEGIN`/`END` lines with the selected label (Base64 only). |
| Hex | Shows a hex dump with 16 bytes per line. |
| Address / ASCII | Adds offsets and printable characters (Hex only). |
| Raw | Shows one continuous hex string. |
| Print / Print Preview | Prints the output. |
| Close | Closes the dialog. |

## Example

**Get the PEM text of a certificate**

1. Open the certificate in the main window.
2. Right-click the root node and select **Binary view**.
3. Select **Base64** and select **PEM**.
4. Select `CERTIFICATE` as the PEM type.
5. Copy the text from the output area.

## Tips and Troubleshooting

- **Address** and **ASCII** work only in Hex mode.
- **PEM** works only in Base64 mode.
- The output area is read-only. Use Data Converter to change data.

## Related Guides

- [Text View](TEXT_VIEW_DLG_EN.md)
- [Data Converter](DATA_CONVERTER_DLG_EN.md)
