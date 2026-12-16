---
title: "BERStudio Document Signer - CMS, CAdES, JWS, and XML Digital Signature"
description: "Sign, verify, encrypt, and decrypt documents as CMS/CAdES, JSON Web Signature (JWS), and XML Signature/Encryption with BERStudio Document Signer."
---

# Document Signer

The **Document Signer** signs and verifies data in CMS, JSON (JWS), and XML formats. Open it from **Service > Document Signer**.

![BERStudio Document Signer dialog on the CMS tab with source data, CMS flags, and output data](../images/doc_signer_dlg.png)

*Figure 1. Document Signer dialog.*

## What It Does

The **Document Signer** signs and checks documents in three common formats:

- **CMS**: binary signature format used by S/MIME and many PKI systems. **CADES** adds extra signed attributes for long-term signatures.
- **JSON (JWS)**: JSON Web Signature, used by web APIs and JWT.
- **XML**: XML Signature (XMLDSig) and XML Encryption.

## Common Controls

| Control | Description |
| --- | --- |
| Source file / Destination file | Reads input from a file and writes output to a file. |
| Use CertMan | Uses a certificate from Certificate Manage. Otherwise a KeyPair Manage key is used. |
| Hash | Hash algorithm. |
| Clear All / Close | Clears all fields or closes the dialog. |

## CMS Tab

| Control | Description |
| --- | --- |
| Source data | Data to sign or a CMS message. |
| Use TimeStamp / TSP | Adds a timestamp from a TSA. |
| CMS Flags | `NO ATTR`, `DETACHED`, `CADES`, `NO CERTS`, `NO SIGS`, `NO INTERN`, `BINARY`, `NO VERIFY`, `PARTIAL`, `NO CRL`, `NO ATTR VERIFY`, `NO SIGNING TIME`. |
| CertMan certificate included in verification | **TrustList**, **Certificate**, **CA List**, **At Time**. |
| Encode / Decode, Auto Detect | Operation mode and command. |
| Run | Runs the command. |
| Output data | The result. **View Signer** shows signer details. **Export** saves it. |

## JSON Tab

Enter a **Payload** and select **Compute Signature** to create a **JWS**. Select **Verify Signature** to check a JWS. **Check Object** validates the JSON.

## XML Tab

Enter an XML **Body**. Select **Signature** or **Encryption**, then **Make** or **Verify**. **CheckBody** validates the XML. Select **Use as a template** to use the XML as a signature template.

## How to Sign (CMS)

1. Open the **CMS** tab and select **Encode**.
2. Enter the source data or select a **Source file**.
3. Select the key and the **Hash**.
4. Select **Signed** and **Run**.

## Example

**Sign a file as CMS with a timestamp**

1. Select **Service > Document Signer** and open the **CMS** tab.
2. Select **Source file** and choose the file.
3. Select **Use CertMan** to sign with a certificate from Certificate Manage.
4. Select **Use TimeStamp** and set the TSA with **TSP**.
5. Select **Encode**, the **Signed** command, and **Run**.
6. Select **Export** to save the signature.

**Create a JWS**

1. Open the **JSON** tab.
2. Enter a JSON payload, for example `{"msg":"hello"}`.
3. Select **Compute Signature**. The **JWS** appears.
4. Select **Verify Signature** to check it.

## Tips and Troubleshooting

- Select **DETACHED** if the signature must be stored separately from the file.
- Select **View Signer** to see who signed and when.
- For XML, select **CheckBody** first to make sure the XML is valid.

## Related Guides

- [PKCS7](PKCS7_DLG_EN.md)
- [TSP Client](TSP_CLIENT_DLG_EN.md)
- [PDF Signer](PDF_SIGNER_DLG_EN.md)
