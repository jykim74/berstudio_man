---
title: "BERStudio BER Compare - Compare Two ASN.1 Files"
description: "Compare two ASN.1 BER/DER files node by node and find differences with BERStudio BER Compare."
---

# BER Compare

The **BER Compare** dialog compares two BER files and highlights the differences. Open it from **Tool > BER Compare**.

![BERStudio BER Compare dialog showing A and B BER trees and their values](../images/ber_compare_dlg.png)

*Figure 1. Comparing two BER files.*

## What It Does

Two files can look the same but have small differences, for example a different serial number or a different encoding of a name. **BER Compare** decodes both files and compares them node by node. Different nodes are easy to see, so you can find the exact change.

## Controls

| Control | Description |
| --- | --- |
| SET order support | Matches SET items even if their order is different. |
| A File / B File, Find | Selects the two files. |
| D | Decodes the file in the main window. |
| A / B BER Information | Decoded trees. Select a node to see the matching node on the other side. |
| BER A and B value | Header and value of the selected nodes. |
| Compare | Compares A and B and shows the result. |
| Show Value | Shows the value panel. |
| Clear / Close | Clears both sides or closes the dialog. |

## How to Compare

1. Select **Find** for **A File** and **B File**, or drag two files onto the dialog.
2. Select **SET order support** if needed.
3. Select **Compare**.
4. Select a node to check its value on both sides.

Nodes are compared by tag, depth, length form, length, and value.

## Example

**Compare two certificates**

1. Select **Tool > BER Compare**.
2. Select **Find** for **A File** and choose the first certificate.
3. Select **Find** for **B File** and choose the second one.
4. Select **Compare**. The status shows if A and B are the same or different.
5. Select a node in the A tree. The matching node in the B tree is selected, and both values appear in the value panel.

## Tips and Troubleshooting

- Turn on **SET order support** when SET items may be in a different order (for example, attributes in a CSR).
- For certificates, CRLs, and CSRs, [X509 Compare](X509_COMPARE_DLG_EN.md) shows the differences by field name.
- Select **Clear** before you compare new files.

## Related Guides

- [X509 Compare](X509_COMPARE_DLG_EN.md)
- [Main Window](MAINWINDOW_EN.md)
