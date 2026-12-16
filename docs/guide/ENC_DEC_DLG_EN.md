---
title: "BERStudio Encrypt/Decrypt - AES, ARIA, SEED, SM4 with GCM and CCM"
description: "Encrypt or decrypt text and files with AES, ARIA, SEED, or SM4, including CBC, CTR, GCM, and CCM modes, in BERStudio."
---

# Encrypt / Decrypt

The **Encrypt / Decrypt** dialog runs symmetric encryption and decryption on data or files. Open it from **Cryptography > Encrypt/Decrypt**.

![BERStudio Encrypt/Decrypt dialog with input data, key, IV, AEAD options, and output data](../images/enc_dec_dlg.png)

*Figure 1. Encrypt / Decrypt dialog.*

## What It Does

**Symmetric encryption** uses the same secret key to encrypt and decrypt. You choose:

- **Algorithm**: AES, ARIA, SEED, or SM4.
- **Mode**: how blocks are chained. CBC and CTR are common. ECB is not safe for real data.
- **IV**: a random start value. Use a new IV for every message.
- **AEAD** modes (GCM, CCM) also protect integrity. They create a **Tag**, which is needed to decrypt.

## Controls

| Control | Description |
| --- | --- |
| Input Data / Input File | Process text, or a source file to a destination file. |
| Init / Update / Final / Reset | Process data in several steps. |
| Key | Key value. Leave empty to select a key from **Key List**. |
| IV | Initialization vector. A shorter IV is padded with zeros to 16 bytes. |
| AEAD | Enables GCM/CCM with **AAD**, **ReqTag Len**, **Tag**, and **CCM Data Len**. |
| Encrypt / Decrypt | Operation mode. |
| Algorithm / Mode | Cipher and mode (CBC, ECB, CTR, CFB, OFB, or GCM/CCM). |
| Padding | Uses padding when the mode needs it. |
| Output Data | Result and its length. **⬆** moves it to the input. |
| Clear All Data / Close | Clears all fields or closes the dialog. |

## How to Encrypt

1. Enter the data or select a file.
2. Enter the **Key** and **IV**.
3. Select the algorithm and mode. For GCM or CCM, select **AEAD** and enter the AAD.
4. Select **Encrypt** and run the operation.

To decrypt, select **Decrypt**, enter the ciphertext and, for AEAD, the **Tag**.

## Example

**Encrypt text with AES-128-CBC**

1. Select **Cryptography > Encrypt/Decrypt**.
2. Enter String `Hello World` in the input.
3. Enter a 16-byte Hex key, for example `000102030405060708090A0B0C0D0E0F`.
4. Enter a 16-byte Hex IV.
5. Select **AES** and **CBC**, and select **Padding**.
6. Select **Encrypt**. The ciphertext appears in **Output Data**.

**Decrypt it again**

1. Select **⬆** to move the ciphertext to the input.
2. Select **Decrypt** and run it with the same key and IV. You get `Hello World` back.

## Tips and Troubleshooting

- Key length: AES-128 = 16 bytes, AES-192 = 24 bytes, AES-256 = 32 bytes. SEED and SM4 = 16 bytes.
- CBC and ECB need **Padding** if the data is not a multiple of 16 bytes.
- With GCM, keep the **Tag**. Decryption fails if the tag or AAD is wrong.
- For files, use the **Input File** tab and set a destination file.

## Related Guides

- [Key List](KEY_LIST_DLG_EN.md)
- [Message Authentication Code](GEN_MAC_DLG_EN.md)
- [PubKey Encrypt/Decrypt](PUB_ENC_DEC_DLG_EN.md)
