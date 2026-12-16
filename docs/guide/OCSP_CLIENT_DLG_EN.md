---
title: "BERStudio OCSP Client - Check Certificate Revocation Status"
description: "Create, send, and verify OCSP requests to check certificate revocation status with the BERStudio OCSP Client."
---

# OCSP Client

The **OCSP Client** checks the revocation status of a certificate with an OCSP server. Open it from **Protocol > OCSP client**.

![BERStudio OCSP Client dialog with OCSP URL, CA cert, certificate, request, verify flags, and response](../images/ocsp_client_dlg.png)

*Figure 1. OCSP Client dialog.*

## What It Does

**OCSP** (Online Certificate Status Protocol, RFC 6960) asks a CA server if a certificate is **good**, **revoked**, or **unknown**. It is faster than downloading a full CRL. The request needs the certificate and its issuer CA certificate. The URL of the OCSP server is usually in the certificate's **AIA** extension.

## Controls

| Control | Description |
| --- | --- |
| OCSP URL | OCSP server address. |
| Set OCSP URL from AIA / Set CA from AIA | Reads the OCSP URL or CA certificate from the certificate's AIA extension. |
| CA cert / Certificate | Issuer CA certificate and the certificate to check. |
| Use Nonce | Adds a nonce to the request. |
| Use Sign | Signs the request with **Sign Certificate** and **Sign PrivateKey**. |
| Encode | Creates the OCSP request. |
| Auto send | Sends the request right after **Encode**. |
| Send | Sends the request. |
| Verify Flags | `NOCHAIN`, `NOSIGS`, `NOINTERN`, `NOCERTS`, `NOVERIFY`, `NOEXPLICIT`, `NOCASIGN`, `NODELEGATED`. |
| OCSP Certificate | Responder certificate for verification. |
| Verify | Verifies the response. |
| View Response / View CertID | Opens [OCSP Response](OCSP_RSP_DLG_EN.md). |
| Clear All / Close | Clears all fields or closes the dialog. |

## How to Check a Certificate

1. Select the **Certificate**.
2. Select **Set OCSP URL from AIA** and **Set CA from AIA**, or enter them.
3. Select **Encode** and **Send**.
4. Select **Verify**, then **View Response** to see the status.

## Example

**Check if a certificate is revoked**

1. Select **Protocol > OCSP client**.
2. Select the certificate in **Certificate**.
3. Select **Set OCSP URL from AIA** and **Set CA from AIA**.
4. Select **Use Nonce** and **Encode**, then **Send**.
5. Select **Verify** to check the response signature.
6. Select **View Response**. The status is shown for the certificate.

## Tips and Troubleshooting

- If **Set CA from AIA** fails, download the CA certificate and select it in **CA cert**.
- Some OCSP servers do not support nonces. Clear **Use Nonce** if the server returns an error.
- Select **Auto send** to send the request right after Encode.

## Related Guides

- [OCSP Response](OCSP_RSP_DLG_EN.md)
- [Certificate Information](CERT_INFO_DLG_EN.md)
- [Certificate Path Validation](CERT_PVD_DLG_EN.md)
