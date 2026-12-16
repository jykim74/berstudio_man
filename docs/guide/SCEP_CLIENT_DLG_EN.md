---
title: "BERStudio SCEP Client - Simple Certificate Enrollment Protocol"
description: "Get the CA certificate, request, renew certificates, and get CRLs with SCEP (RFC 8894) in the BERStudio SCEP Client."
---

# SCEP Client

The **SCEP Client** requests certificates with the Simple Certificate Enrollment Protocol (SCEP). Open it from **Protocol > SCEP client**.

![BERStudio SCEP Client dialog with SCEP URL, CA cert, certificate and key, request, and response](../images/scep_client_dlg.png)

*Figure 1. SCEP Client dialog.*

## What It Does

**SCEP** (Simple Certificate Enrollment Protocol, RFC 8894) is a simple way to request certificates. It is common for network devices such as routers and VPN gateways. The request is a CSR inside a signed and encrypted PKCS#7 message.

## Controls

| Control | Description |
| --- | --- |
| SCEP URL | SCEP server address. |
| CA Cert / GetCA | CA certificate. **GetCA** downloads it. |
| Certificate / Private Key | Your keys. Select **Enc PrivateKey** and enter the **Password** if needed. |
| Sender Nonce / Transaction ID | Message identifiers. |
| Command | **Issue**, **Update**, or **GetCRL**. |
| Make | Creates the request. |
| Send | Sends the request. |
| Verify | Verifies the response. |
| Clear All / Close | Clears all fields or closes the dialog. |

## How to Request a Certificate

1. Enter the **SCEP URL** and select **GetCA**.
2. Select the private key.
3. Select **Issue** and **Make**.
4. Select **Send** and **Verify**.

## Example

**Request a certificate**

1. Select **Protocol > SCEP client**.
2. Enter the **SCEP URL** and select **GetCA**.
3. Select your **Private Key**.
4. Select **Issue** and **Make**. The request is created.
5. Select **Send**, then **Verify** to check and open the response.

## Tips and Troubleshooting

- Some servers need a challenge password in the CSR.
- Use **GetCRL** to download the CRL of the CA.
- **Transaction ID** links the request and the response.

## Related Guides

- [KeyPair Manage](KEY_PAIR_MAN_DLG_EN.md)
- [PKCS7](PKCS7_DLG_EN.md)
- [EST Client](EST_CLIENT_DLG_EN.md)
