---
title: "BERStudio PKCS7 - Create, Sign, Verify, Encrypt CMS Messages"
description: "Create and decode PKCS#7/CMS Data, DigestedData, SignedData, and EnvelopedData messages, and sign, verify, encrypt, or decrypt with BERStudio."
---

# PKCS7

The **PKCS7** dialog creates and decodes PKCS#7/CMS messages. Open it from **Cryptography > PKCS7**.

![BERStudio PKCS7 dialog with source data, certificate and private key, PKCS7 flags, and output data](../images/pkcs7_dlg.png)

*Figure 1. PKCS7 dialog.*

## What It Does

**PKCS#7**, also called **CMS** (Cryptographic Message Syntax), is a standard format for signed or encrypted data. It is used in S/MIME email, code signing, and time-stamping.

- **Data**: plain data in a CMS wrapper.
- **Digest**: data with its hash.
- **Signed**: data with one or more signatures and certificates.
- **Enveloped**: data encrypted for a recipient certificate.

## Controls

| Control | Description |
| --- | --- |
| Encode / Decode | Creates a message or processes one. |
| Source Data | Input data. **Read File** loads a file. |
| Certificate / PrivateKey | Signer or recipient keys. Select **Encrypted PrivateKey** and enter the **Password** if needed. |
| PKCS7 Flags | `NOCERTS`, `NOVERIFY`, `NOCHAIN`, `NOSIGS`, `NOINTERN`, `DETACHED`, `BINARY`, `NOATTR`. |
| CertMan certificate included in verification | Adds **Trust List**, **CA List**, or **Certificate** from CertMan. **At Time** sets the check time. |
| Command | Data, Digest, Signed, Enveloped, Add Signed (encode), or Verify and decrypt (decode). |
| Auto Detect | Detects the CMS type when decoding. |
| Run | Runs the command. |
| Output Data | Result. **V**, **D**, **T** view, decode, or show the type. **Export** saves it. |
| Clear All Data / Close | Clears all fields or closes the dialog. |

## How to Sign

1. Select **Encode**.
2. Enter the **Source Data**.
3. Select the **Certificate** and **PrivateKey**.
4. Select the **Signed** command and **Run**.

## How to Verify or Decrypt

1. Select **Decode** and enter the CMS data.
2. Keep **Auto Detect** on, or select the command.
3. Select keys or trust options as needed and **Run**.

## Example

**Create and verify a signed message**

1. Select **Cryptography > PKCS7** and **Encode**.
2. Enter String `hello` in **Source Data**.
3. Select the signer **Certificate** and **PrivateKey**.
4. Select the **Signed** command and **Run**. The CMS message appears in **Output Data**.
5. Select **⬆** to move it to the input, then select **Decode**.
6. Keep **Auto Detect** on and select **Run**. The signature is verified and `hello` is shown.

## Tips and Troubleshooting

- Select **DETACHED** to create a signature without the data inside. You need the original data to verify it.
- Select **NOVERIFY** to skip certificate chain checks during tests.
- Use **T** on the output to check the CMS type.
- Select **Export** to save the result as `.p7b` or `.der`.

## Related Guides

- [CMS Information](CMS_INFO_DLG_EN.md)
- [Document Signer](DOC_SIGNER_DLG_EN.md)
- [Sign/Verify](SIGN_VERIFY_DLG_EN.md)
