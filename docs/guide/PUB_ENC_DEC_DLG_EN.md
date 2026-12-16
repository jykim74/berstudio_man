---
title: "BERStudio PubKey Encrypt/Decrypt - RSA OAEP, SM2, ECIES"
description: "Encrypt and decrypt data with RSA (PKCS#1 v1.5, OAEP), SM2, or ECDSA keys (ECIES) in BERStudio."
---

# PubKey Encrypt / Decrypt

The **PubKey Encrypt/Decrypt** dialog encrypts data with a public key and decrypts it with the private key. It supports RSA, SM2, and ECDSA (ECIES). Open it from **Cryptography > PubKey Encrypt/Decrypt**.

![BERStudio PubKey Encrypt/Decrypt dialog with input data, key selection, ECIES parameters, and output data](../images/pub_enc_dec_dlg.png)

*Figure 1. PubKey Encrypt/Decrypt dialog.*

## What It Does

**Public key encryption** uses two keys. Anyone can encrypt with the **public key**, but only the owner of the **private key** can decrypt. It is usually used to encrypt small data, such as a symmetric key.

- **RSA**: choose V15 (PKCS#1 v1.5) or OAEP padding. OAEP is recommended.
- **SM2**: Chinese standard elliptic curve encryption.
- **ECIES** (ECDSA keys): creates extra values (IV, Tag, ephemeral PublicKey) that you need for decryption.

## Controls

| Control | Description |
| --- | --- |
| Use CertMan / Use KeyPairMan key | Selects keys from Certificate Manage or KeyPair Manage. |
| Input Data | Data to encrypt or decrypt. |
| Cert or PubKey | Certificate or public key for encryption. |
| PrivateKey | Private key for decryption. Select **Encrypted PrivateKey** and enter the **Password** if needed. |
| ECIES parameters | **IV**, **Tag**, and ephemeral **PublicKey** for ECDSA keys. |
| Encrypt / Decrypt | Operation mode. |
| For RSA | **V15** or **OAEP** padding. |
| Output Data | Result and length. **⬆** moves it to the input. |
| Clear All Data / Close | Clears all fields or closes the dialog. |

## How to Use

1. Select **Encrypt** or **Decrypt**.
2. Enter the **Input Data**.
3. Select the public key (encrypt) or private key (decrypt).
4. For RSA, select the padding. For ECIES decryption, enter the **IV**, **Tag**, and **PublicKey**.
5. Run the operation.

!!! note
    For ECIES, keep the IV, Tag, and PublicKey with the ciphertext. You need them to decrypt.

## Example

**Encrypt with RSA-OAEP**

1. Select **Cryptography > PubKey Encrypt/Decrypt**.
2. Select **Encrypt** and enter String `secret data`.
3. Choose the certificate or public key in **Cert or PubKey**.
4. Select **OAEP** and run **Encrypt**.

**Decrypt**

1. Select **⬆** to move the result to the input.
2. Select **Decrypt** and choose the matching **PrivateKey**.
3. Select **OAEP** and run **Decrypt**. You get `secret data` back.

## Tips and Troubleshooting

- RSA can encrypt only a small amount of data (for a 2048-bit key with OAEP, about 190 bytes).
- Decryption must use the same padding (V15 or OAEP) as encryption.
- For ECIES, copy the IV, Tag, and PublicKey together with the ciphertext.

## Related Guides

- [Sign/Verify](SIGN_VERIFY_DLG_EN.md)
- [Encrypt/Decrypt](ENC_DEC_DLG_EN.md)
- [KeyPair Manage](KEY_PAIR_MAN_DLG_EN.md)
