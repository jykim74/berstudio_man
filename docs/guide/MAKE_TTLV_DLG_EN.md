---
title: "BERStudio Make TTLV - Create a KMIP TTLV Item"
description: "Create a KMIP TTLV item from a tag, type, and value with the BERStudio Make TTLV dialog."
---

# Make TTLV

The **Make TTLV** dialog creates one KMIP TTLV item from a tag, type, and value. Open it from **KMIP > Make TTLV**. It also opens when you insert or edit a node in the TTLV tree.

![BERStudio Make TTLV dialog with tag, type, length, value, header, and TTLV output](../images/make_ttlv_dlg.png)

*Figure 1. Make TTLV dialog.*

## What It Does

Each TTLV item has four parts:

| Part | Size | Example |
| --- | --- | --- |
| Tag | 3 bytes | `420094` = UniqueIdentifier |
| Type | 1 byte | `07` = TextString |
| Length | 4 bytes | `00000005` |
| Value | padded to 8 bytes | `3132333435000000` |

**Make TTLV** calculates the header and padding for you.

## Controls

| Control | Description |
| --- | --- |
| Tag | KMIP tag (3 bytes, Hex) or tag name. |
| Type | Structure, Integer, LongInteger, BigInteger, Enumeration, Boolean, TextString, ByteString, DateTime, Interval, DateTimeExtended. |
| Length | Value length. |
| Value | Item value. |
| Header | Tag, type, and length bytes. |
| TTLV | The full encoded item. |
| OK / Cancel | Creates the item or cancels. |

## How to Make TTLV

1. Select the **Tag** and **Type**.
2. Enter the **Value**.
3. Check the **TTLV** output and select **OK**.

## Example

**Make a UniqueIdentifier item**

1. Select **KMIP > Make TTLV**.
2. Enter the tag `420094` (UniqueIdentifier).
3. Select **TextString** as **Type**.
4. Enter `12345` in **Value**.
5. Check **TTLV**. It shows the header `42009407 00000005` and the padded value.
6. Select **OK**.

## Tips and Troubleshooting

- Values are padded with zeros to a multiple of 8 bytes. **Length** is the real length without padding.
- For a **Structure**, add child items with **Insert node** in the TTLV tree.

## Related Guides

- [TTLV View](TTLV_MAINWINDOW_EN.md)
- [TTLV Encoder](TTLV_ENCODER_DLG_EN.md)
- [Make BER](MAKE_BER_DLG_EN.md)
