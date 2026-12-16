---
title: "BERStudio Find - Search ASN.1 BER and KMIP TTLV Nodes"
description: "Search BER or TTLV nodes by value, tag, and class with the BERStudio Find dialog."
---

# Find

The **Find** dialog searches the open BER or TTLV data for a value. Open it from **Edit > Find**.

![BERStudio Find dialog searching for the string Root with the match highlighted in the Hex view](../images/find_dlg.png)

*Figure 1. Searching for the string "Root". The match is highlighted in the Hex view.*

## What It Does

A certificate or CMS file can have hundreds of nodes. **Find** helps you jump to the node you need. You can search by value (for example, the text `Root` or the OID `2.5.4.3`) and, if needed, also by tag (for example, only `UTF8String` nodes).

## Controls

| Control | Description |
| --- | --- |
| Header Check | Also matches the node header (tag). |
| Matched | Finds only exact matches. |
| BER tab | **Class**, **Tag**, **Tag ID**, and **Constructed** filters. **Header** shows the header byte. |
| TTLV tab | **Tag** (6 hex digits) and **Type** filters. **Any** matches all types. |
| Search value | Value format (String, Hex, Decimal, OID) and the value. |
| Hex value | The search value in Hex and its length. |
| Next / Previous | Moves to the next or previous match. |
| Edit | Edits the selected node. |
| Close | Closes the dialog. |

## How to Search

1. Open BER or TTLV data in the main window.
2. Select **Edit > Find**.
3. Select the value format and enter the value.
4. To filter by tag, select **Header Check** and set the tag.
5. Select **Next** or **Previous**.

## Example

**Find the Common Name OID in a certificate**

1. Open a certificate in the main window.
2. Select **Edit > Find**.
3. In **Search value**, select **OID** and enter `2.5.4.3` (Common Name).
4. Select **Next**. The first matching node is selected in the tree.
5. Select **Next** again to find the next match (for example, in the issuer and the subject).

**Find only UTF8String nodes with a value**

1. Select **Header Check**.
2. On the **BER** tab, set **Class** to **Universal** and **Tag** to **UTF8String**.
3. Enter the text in **Search value** and select **Next**.

## Tips and Troubleshooting

- Check **Hex value** to see the bytes that will be searched.
- Clear **Matched** to find a value that is part of a longer value.
- If nothing is found, check the value format (String, Hex, Decimal, OID).
- Select **Edit** to change the value of the found node.

## Related Guides

- [Main Window](MAINWINDOW_EN.md)
- [TTLV View](TTLV_MAINWINDOW_EN.md)
