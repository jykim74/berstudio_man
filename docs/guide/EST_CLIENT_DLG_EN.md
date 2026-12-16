---
title: "BERStudio EST Client - Enrollment over Secure Transport (RFC 7030)"
description: "Get CA certificates, enroll, and re-enroll certificates with EST (RFC 7030) in the BERStudio EST Client."
---

# EST Client

The **EST Client** requests certificates with Enrollment over Secure Transport (EST, RFC 7030). Open it from **Protocol > EST client**.

![BERStudio EST Client dialog with EST URL, CA cert, certificate and key, authorization, request, and response](../images/est_client_dlg.png)

*Figure 1. EST Client dialog.*

## What It Does

**EST** (Enrollment over Secure Transport, RFC 7030) requests certificates over HTTPS. It is a modern replacement for SCEP. The client can authenticate with a user ID and password or with an existing certificate (TLS client authentication).

## Commands

| Command | Description |
| --- | --- |
| cacerts | Gets CA certificates. |
| simpleenroll | Requests a new certificate. |
| simplereenroll | Renews a certificate. |
| csrattrs | Gets the CSR attributes the server needs. |

## Controls

| Control | Description |
| --- | --- |
| EST URL | EST server address. |
| CA Cert / Get CA | CA certificate. **Get CA** downloads it. |
| Certificate / Private Key | Your keys for TLS client auth or re-enroll. |
| EST Server requires authorization | **UserID** and **Passwd** for HTTP authentication. |
| Make | Creates the request. |
| Send | Sends the request. |
| View Certificate | Shows the issued certificate. |
| Clear All / Close | Clears all fields or closes the dialog. |

## How to Enroll

1. Enter the **EST URL** and select **Get CA**.
2. Select the private key and enter the authorization if needed.
3. Select **simpleenroll**, **Make**, and **Send**.
4. Select **View Certificate**.

## Example

**Enroll a new certificate**

1. Select **Protocol > EST client**.
2. Enter the **EST URL** and select **Get CA**.
3. Select your **Private Key**.
4. If needed, select **EST Server requires authorization** and enter **UserID** and **Passwd**.
5. Select **simpleenroll** and **Make**, then **Send**.
6. Select **View Certificate**.

## Tips and Troubleshooting

- Use **simplereenroll** with your current certificate to renew it.
- Use **csrattrs** to see which CSR attributes the server needs.

## Related Guides

- [SCEP Client](SCEP_CLIENT_DLG_EN.md)
- [CMP Client](CMP_CLIENT_DLG_EN.md)
- [KeyPair Manage](KEY_PAIR_MAN_DLG_EN.md)
