---
title: "BERStudio TTLV Encoder - Build KMIP Request Messages"
description: "Build KMIP request messages such as Create, Get, Register, Locate, Encrypt, Sign, and attribute operations with the BERStudio TTLV Encoder."
---

# TTLV Encoder

The **TTLV Encoder** builds KMIP request messages. Open it from **KMIP > TTLV Encoder**.

![BERStudio TTLV Encoder dialog with authentication, command parameters, and output](../images/ttlv_encoder_dlg.png)

*Figure 1. TTLV Encoder dialog.*

## What It Does

A full KMIP request has many nested items: a request header, a batch item, the operation, and the payload. Building it by hand is slow. The **TTLV Encoder** builds a complete request from a few fields. Choose the command, fill in the values, and select **Encode**.

## Commands

| Group | Commands |
| --- | --- |
| Object | Create, Activate, Get, Destroy, Register, Locate, CreateKeyPair |
| Cryptography | Encrypt, Decrypt, Sign, Verify, Hash, RNGSeed, RNGRetrieve |
| Attribute | AddAttribute, GetAttributes, ModifyAttribute, GetAttributeList, DeleteAttribute |

## Controls

| Control | Description |
| --- | --- |
| Authentication | **UserID** and **Password** for the KMIP server. |
| Command | Request type. |
| UUID | Unique identifier of the object. |
| ObjectType | Secret key, private key, public key, or certificate. |
| Algorithm / KeyLength / Mode | RSA, ECDSA (P-256, P-384, P-521), or AES (16, 24, 32 bytes) with mode. |
| IV / Hash | IV and hash for crypto commands. |
| Attribute | Attribute name and value. |
| Input / Signature | Data for crypto commands. **Find** loads a file. |
| Encode | Creates the request. |
| Output | The TTLV request. **D** decodes it. |
| OK / Clear All / Close | Uses the request, clears fields, or closes the dialog. |

## How to Build a Request

1. Select the **Command**.
2. Fill in the fields the command needs.
3. Select **Encode**.
4. Select **OK** to use the request in the [TTLV Client](TTLV_CLIENT_DLG_EN.md).

## Example

**Create an AES-256 key on the server**

1. Select **KMIP > TTLV Encoder**.
2. Select the **Create** command.
3. Set **ObjectType** to SecretKey, **Algorithm** to AES, and **KeyLength** to 32.
4. Enter **UserID** and **Password** if the server needs them.
5. Select **Encode**. The request appears in **Output**.
6. Select **OK** to send it with the [TTLV Client](TTLV_CLIENT_DLG_EN.md).

**Get a key by UUID**

1. Select **Get**.
2. Enter the **UUID** returned by Create.
3. Select **Encode**.

## Tips and Troubleshooting

- Select **D** to check the request in the TTLV tree before you send it.
- Most commands after Create need the **UUID** of the object.

## Related Guides

- [TTLV Client](TTLV_CLIENT_DLG_EN.md)
- [TTLV View](TTLV_MAINWINDOW_EN.md)
