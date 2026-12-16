---
title: "BERStudio Certificate Manage - Manage Certificates, CA, CRL, Trust Root, PFX"
description: "Manage end entity certificates, other certificates, CA certificates, CRLs, and trusted root CAs, and import or export PKCS#12 (PFX) files with BERStudio."
---

# Certificate Manage

The **Certificate Manager** stores certificates, CA certificates, CRLs, and trusted root CAs. Other dialogs can use them with **Use CertMan**. Open it from **Service > Certificate Manage**.

![BERStudio Certificate Manager dialog on the End Entity tab with certificate list and action buttons](../images/cert_man_dlg.png)

*Figure 1. Certificate Manager dialog.*

## What It Does

Certificate Manage is BERStudio's certificate store. It keeps different kinds of PKI data in separate tabs:

- **End Entity**: your certificates with private keys (for signing and decryption).
- **Other Cert**: other people's certificates (for verification and encryption).
- **CA**: intermediate CA certificates (for building chains).
- **CRL**: revocation lists.
- **Trust RootCA**: root CAs you trust.

Many dialogs have a **Use CertMan** option that picks keys and certificates from this store.

## Tabs

| Tab | Description |
| --- | --- |
| End Entity | Your certificates with private keys. Sign, verify, encrypt, decrypt, view, decode, change password, delete, **Import PFX**, **Export PFX**. |
| Other Cert | Other certificates without private keys. **Add Cert**, **Remove Cert**, **Export Cert**, view, decode. |
| CA | CA certificates. **Add CA**, **Remove CA**, **Export CA**, view, decode. |
| CRL | CRLs. **Add CRL**, **Remove CRL**, **Export CRL**, view, decode. |
| Trust RootCA | Trusted root CAs. **Add Trust**, **Remove Trust**, **Load System Trust**. |
| Tools | PFX tools: make a PFX from a certificate and private key (**Encrypt PFX**) or extract them (**Decrypt PFX**). |

## How to Import a PFX

1. Open the **End Entity** tab.
2. Select **Import PFX** and choose the file.
3. Enter the PFX password.

## How to Use a Certificate

1. Select a certificate in the list.
2. Enter the **Password** for the private key.
3. Select **Run Sign**, **Run Verify**, **Run Encrypt**, or **Run Decrypt**.

## Example

**Import a PFX and sign with it**

1. Select **Service > Certificate Manage**.
2. Open **End Entity** and select **Import PFX**.
3. Choose the `.pfx` or `.p12` file and enter its password.
4. Select the certificate in the list and enter the private key **Password**.
5. Select **Run Sign**. The Sign/Verify dialog opens with this certificate.

**Trust the system root CAs**

1. Open **Trust RootCA**.
2. Select **Load System Trust**.

## Tips and Troubleshooting

- Change the store folder in **Settings > Advanced > Certificate Path**.
- Select **Check KeyPair** on End Entity to confirm the certificate matches its private key.
- Use **Change Passwd** to change the private key password.

## Related Guides

- [KeyPair Manage](KEY_PAIR_MAN_DLG_EN.md)
- [Certificate Path Validation](CERT_PVD_DLG_EN.md)
- [Certificate Information](CERT_INFO_DLG_EN.md)
