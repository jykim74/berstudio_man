---
title: "BERStudio Content Help - ASN.1 Modules and PKI RFCs"
description: "Browse ASN.1 modules, PKI RFCs, PKIX documents, and saved links in the BERStudio Content Help window."
---

# Content Help

The **Content Help** window shows ASN.1 modules, PKI RFCs, and useful links. Open it from **Help > Content**.

![BERStudio Content Help window with the Information Menu tree and the PKCS10 ASN.1 module](../images/content_main.png)

*Figure 1. Content Help showing the PKCS10 ASN.1 module.*

## What It Does

When you work with ASN.1 data, you often need to check the original definition. For example, what fields a certificate request has, or what an RFC says about OCSP. **Content Help** collects these references in one window: ASN.1 modules (PKCS#1, PKCS#7, PKCS#10, CMP, and more), PKI RFCs, PKIX documents, and your own links.

## Screen Areas

| Area | Description |
| --- | --- |
| Information Menu | Tree of items: **PKI Standard** (ASN1, RFC), **PKIX**, and **Link**. |
| URI | Address of the selected item. Built-in modules use a resource path such as `:/ASN1/PKCS10.asn1`. |
| Open URI | Opens an HTTP or HTTPS address in the web browser. |
| Content pane | Shows the selected document. |

## Toolbar and Menus

| Command | Description |
| --- | --- |
| Save | Saves the displayed content to a file. |
| Print / Print Preview | Prints the displayed content. |
| Expand All / Expand Node | Expands the tree. |
| Collapse All / Collapse Node | Collapses the tree. |
| Show Menu / Hide Menu | Shows or hides the Information Menu. |
| Link Manage | Adds or edits your own links. |
| Quit | Closes the window. |

## How to Use

1. Expand a group in **Information Menu**.
2. Select an item. The content appears on the right.
3. For a web document, select **Open URI** to open it in the browser.

!!! note
    RFC and PKIX documents are downloaded the first time you open them and are cached locally.

## Example

**Check the definition of a CSR**

1. Select **Help > Content**.
2. In **Information Menu**, expand **PKI Standard > ASN1**.
3. Select **PKCS10**. The ASN.1 module appears on the right.
4. Find `CertificationRequestInfo` to see the fields: `version`, `subject`, `subjectPKInfo`, and `attributes`.
5. Compare it with a CSR you opened in the main window.

## Tips and Troubleshooting

- An RFC needs an internet connection the first time. After that it is loaded from the local cache.
- To add your own web page, select **Link Manage**.
- If the Information Menu is hidden, select **Show Menu**.

## Related Guides

- [Main Window](MAINWINDOW_EN.md)
- [OID Information](OID_INFO_DLG_EN.md)
