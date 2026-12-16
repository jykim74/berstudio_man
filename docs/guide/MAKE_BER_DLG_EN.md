---
title: "BERStudio Make BER - Create ASN.1 BER/DER Encoded Data"
description: "Create a BER/DER-encoded ASN.1 value from a tag class, tag number, and value with BERStudio Make BER."
---

# Make BER

The **Make BER** dialog builds a BER-encoded value from a tag and a value. Open it from **Tool > Make BER**.

![BERStudio Make BER dialog creating an OctetString with value 12345678](../images/make_ber_dlg.png)

*Figure 1. Creating an OCTET STRING.*

## What It Does

Every BER item has three parts: **Tag** (what type it is), **Length** (how many bytes the value has), and **Value**. **Make BER** builds these bytes for you. Choose the type and enter the value, and the dialog calculates the header and length.

The tag byte has three parts:

- **Class** (2 bits): Universal, Application, Context-specific, or Private.
- **Constructed** (1 bit): set when the value contains other BER items.
- **Tag number** (5 bits): for example 2 = INTEGER, 4 = OCTET STRING, 16 = SEQUENCE.

## Controls

| Control | Description |
| --- | --- |
| More Types | Shows more Universal tag types. |
| Class | **Universal**, **Application**, **Content-Specific**, or **Private**. |
| Constructed | Sets the constructed bit. SEQUENCE and SET are always constructed. |
| Indefinite | Uses indefinite length (ends with `00 00`). Only for constructed values. |
| Tag | Tag type (Universal) or tag number in Hex (other classes). |
| [T] 0b / L | Tag byte in binary and the length field in Hex. |
| Value | Value format (**Hex**, **String**, **Base64**) and the value. |
| C | Clears the value. |
| Make Value | Helps enter values such as Integer, BitString, or ObjectIdentifier. |
| BER Header / BER | Generated header and the full encoded value. |
| Make | Creates the value and opens it in the main window. |
| Close | Closes the dialog. |

## How to Make BER

1. Select the **Class** and the **Tag**.
2. Set **Constructed** or **Indefinite** if needed.
3. Select the value format and enter the value.
4. Check the **BER** output and select **Make**.

!!! note
    A BOOLEAN value must be one byte. The first byte of a BIT STRING (unused bits) must be `00`–`07`. NULL has no value.

## Example

**Make an OCTET STRING**

1. Select **Tool > Make BER**.
2. Set **Class** to **Universal** and **Tag** to **OctetString**.
3. Select **Hex** and enter `12345678` in **Value**.
4. **BER** shows `040412345678`: tag `04`, length `04`, and the value.
5. Select **Make** to open it in the main window.

**Make a context-specific tag [0]**

1. Set **Class** to **Content-Specific** and enter `0` as the tag number.
2. Select **Constructed** if the value contains other BER items.
3. Enter the value and select **Make**.

## Tips and Troubleshooting

- Use **More Types** to see all Universal types.
- Use **Make Value** to enter an INTEGER as a number or an OID as `1.2.3.4` instead of Hex.
- BOOLEAN must be one byte (`00` or `FF`).
- BIT STRING: the first byte is the number of unused bits (`00`–`07`).

## Related Guides

- [Number Converter](NUM_CONVERTER_DLG_EN.md)
- [Main Window](MAINWINDOW_EN.md)
- [Make TTLV](MAKE_TTLV_DLG_EN.md)
