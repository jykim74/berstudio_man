---
title: "BERStudio Main Window - ASN.1 BER/DER Viewer"
description: "Learn the BERStudio main window: the BER tree, Hex/XML/Text/JSON views, the information and log panels, menus, and toolbars."
---

# Main Window

The BERStudio main window decodes ASN.1 BER/DER data and shows it as a tree. Open a file to start.

![BERStudio main window with the BER tree on the left, the Hex view on the right, and the information panel at the bottom](../images/mainwindow.png)

*Figure 1. BERStudio main window with a decoded certificate chain.*

## What It Does

ASN.1 data such as certificates and keys is stored as binary bytes in BER or DER format. These bytes are hard to read directly. BERStudio reads the bytes and shows them as a **tree**. Each node in the tree is one ASN.1 item, such as a `SEQUENCE`, an `INTEGER`, or an `OBJECT IDENTIFIER`.

When you select a node, BERStudio highlights its bytes in the Hex view and shows its details (tag, class, length, offset) in the **information** tab. This makes it easy to see how each value is encoded.

## Screen Areas

| Area | Description |
| --- | --- |
| Menu bar | File, Edit, View, Tool, Cryptography, Service, Protocol, KMIP, and Help menus. |
| Toolbar | Shortcuts for common commands. Choose the visible buttons in the **View** menu. |
| BER tree (left) | The decoded ASN.1 structure. Select a node to view its data. |
| Data view (upper right) | Shows the data in **Hex**, **XML**, **Text**, or **JSON** tabs. In the Hex tab, the selected node is highlighted. |
| information tab (lower right) | Details of the selected node: header, tag, class, length, offset, and value. |
| Log tab (lower right) | Messages and operation output. |

## Menus

| Menu | Purpose |
| --- | --- |
| **File** | New window, open BER/certificate/CRL/CSR/key/CMS files, save, recent files, print, and quit. |
| **Edit** | Copy information, Hex, or Base64; expand or collapse nodes; move to the previous/next node; find. |
| **View** | Show or hide toolbar buttons. **Set Default** restores the default toolbars. |
| **Tool** | Decode BER, data and number converters, OID information, make/check/compare BER, get BER from URI, binary and text views. |
| **Cryptography** | Keys, hash, MAC, encryption, signatures, key agreement, PKCS7, secret sharing, path validation, OTP, VID, BN calculator, private key creation. |
| **Service** | Key pair and certificate management, key list, SSL check, X509 compare, document and PDF signing, CAVP. |
| **Protocol** | OCSP, TSP, CMP, SCEP, ACME, and EST clients. |
| **KMIP** | Decode, make, encode, and send KMIP TTLV messages. |
| **Help** | Settings, log control, content help, license information, manual, bug report, Q&A, and About. |

## Tree Context Menu

Right-click a node in the BER tree to use these commands:

- **Copy Information**, **Copy as hex**, **Copy as base64**
- **Save node**, **Save node value**
- **Insert node** and **View node** (constructed nodes), **Edit node** (primitive nodes)
- **Change to definite length** (indefinite-length nodes)
- **Binary view**, **Text view**
- **Explain with AI** (when AI is enabled in the build)
- **Delete node**
- **Expand node** (OCTET STRING or BIT STRING that contains encoded data)

Editing commands need a license.

## Basic Use

1. Select **File > Open...** and choose a BER, DER, or PEM file.
2. Select a node in the tree.
3. Check the bytes in the **Hex** tab and the details in the **information** tab.
4. Select **File > Save** to save changes.

!!! tip
    Drag the splitters to resize the tree, the data view, and the information panel.

## Example

**View the structure of a certificate**

1. Select **File > Open Certificate** (or **File > Open...**) and choose a `.pem`, `.crt`, or `.der` file.
2. The tree shows the top `Sequence`. Select **Edit > Expand All** to open all nodes.
3. Select the `Integer` node under the first inner `Sequence`. This is the serial number.
4. Look at the **Hex** tab. The bytes of the serial number are highlighted.
5. Look at the **information** tab. It shows the header (for example `0210`), the class (`Universal`), and the length.
6. Right-click the node and select **Copy as hex** to copy the value.

## Tips and Troubleshooting

- PEM files (text with `-----BEGIN ...-----`) are decoded automatically.
- If a node shows `OctetString` or `BitString` that contains more ASN.1 data, right-click it and select **Expand node**.
- Use **Edit > Find** to search for a value, such as a name or an OID.
- If the XML, Text, JSON, or Log tab is grayed out, check your license in **Help > License Information**.
- Drag a file onto the main window to open it.

## Related Guides

- [Decode BER](DECODE_DATA_DLG_EN.md)
- [Find](FIND_DLG_EN.md)
- [TTLV View](TTLV_MAINWINDOW_EN.md)
- [Settings](SETTINGS_DLG_EN.md)
