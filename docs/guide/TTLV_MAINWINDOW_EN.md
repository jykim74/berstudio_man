---
title: "BERStudio TTLV View - KMIP Message Viewer"
description: "View and edit KMIP TTLV messages in the BERStudio main window: TTLV tree, Hex view, and node commands."
---

# TTLV View

When the main window opens KMIP TTLV data, the left tree shows the TTLV structure instead of the BER tree. The window title shows **TTLV**.

![BERStudio main window showing a decoded KMIP TTLV message tree](../images/ttlv_mainwindow.png)

*Figure 1. TTLV view in the main window.*

## What It Does

KMIP (Key Management Interoperability Protocol) sends messages between a client and a key server. KMIP messages use **TTLV** encoding: each item has a **Tag** (3 bytes), a **Type** (1 byte), a **Length** (4 bytes), and a **Value**. A `Structure` item contains other items, so a message forms a tree.

BERStudio shows a TTLV message in the same main window as BER data. Each node shows the tag name (for example `RequestMessage` or `UniqueIdentifier`), the type, and the value.

## How to Open TTLV Data

- Select **KMIP > Decode TTLV** and enter TTLV data. See [Decode TTLV](DECODE_TTLV_DLG_EN.md).
- Select **File > Open...** and choose a TTLV file. BERStudio detects the TTLV format.
- Create a message with [Make TTLV](MAKE_TTLV_DLG_EN.md) or [TTLV Encoder](TTLV_ENCODER_DLG_EN.md).

## Screen Areas

| Area | Description |
| --- | --- |
| TTLV tree (left) | KMIP items as Tag-Type-Length-Value nodes. Structures contain child items. |
| Data view (upper right) | The raw bytes of the message. The selected item is highlighted. |
| information tab (lower right) | Tag, type, length, and value of the selected item. |

## Tree Context Menu

Right-click an item to use:

- **Copy Information**, **Copy as hex**, **Copy as base64**
- **Save node**, **Save node value**
- **Binary view**, **Text view**
- **Insert node** (Structure items) or **Edit node** (other items)
- **Delete node** (not available for the root)

The **Edit** menu commands (Expand, Collapse, Previous/Next Node, Find) also work in the TTLV tree.

## Example

**Inspect a KMIP request**

1. Select **KMIP > Decode TTLV**.
2. Select **Hex** and paste a KMIP message, for example a request that starts with `420078 01`.
3. Select **Decode**. The tree shows `RequestMessage` as the root.
4. Expand `RequestHeader` and `BatchItem` to see the operation and its payload.
5. Select a node to see its bytes in the Hex view and its details in the **information** tab.

## Tips and Troubleshooting

- If you get "The data is not TTLV format", check that the data starts with a valid tag (`42xxxx`) and that you selected the correct input format.
- To edit a value, right-click the node and select **Edit node**. To add a child to a Structure, select **Insert node**.
- Select **File > Save** to save the edited message.

## Related Guides

- [Decode TTLV](DECODE_TTLV_DLG_EN.md)
- [Make TTLV](MAKE_TTLV_DLG_EN.md)
- [TTLV Encoder](TTLV_ENCODER_DLG_EN.md)
- [TTLV Client](TTLV_CLIENT_DLG_EN.md)
