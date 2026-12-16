---
title: "BERStudio CMP Client - Certificate Management Protocol (IR, CR, KUR, RR)"
description: "Issue, update, and revoke certificates with CMP (RFC 4210) commands GENM, IR, CR, P10CR, KUR, and RR in the BERStudio CMP Client."
---

# CMP Client

The **CMP Client** issues, updates, and revokes certificates with the Certificate Management Protocol (CMP). Open it from **Protocol > CMP client**.

![BERStudio CMP Client dialog with CMP URL, CA cert, ref num, auth code, subject DN, GENM options, request, and response](../images/cmp_client_dlg.png)

*Figure 1. CMP Client dialog.*

## What It Does

**CMP** (Certificate Management Protocol, RFC 4210) is used to talk to a CA. With CMP you can get a first certificate, renew it with a new key, and revoke it. For the first certificate (IR), the CA gives you a **reference number** and an **authorization code** out of band (for example, by email). These prove who you are.

## Commands

| Command | Description |
| --- | --- |
| GENM / SignGENM | General message, for example to get CA certificates. |
| IR | Initial certificate request. |
| CR | Certificate request with an existing certificate. |
| P10CR | Request with a PKCS#10 CSR. |
| KUR | Key update request. |
| RR | Revocation request. |

## Controls

| Control | Description |
| --- | --- |
| CMP URL | CMP server address. |
| CA Cert | CA certificate. |
| Certificate / Private Key | Your current certificate and key (CR, KUR, RR, SignGENM). |
| Ref Num / Auth Code | Reference number and authorization code from the CA (IR). |
| Subject DN / Make DN | Subject of the new certificate. |
| GENM tab | Info to request: CA CERTS, CERT PROFILE, ROOT CA CERT, CURRENT CRL, SIGN KEY PAIR TYPES. |
| GENP tab | General response values. |
| Command / Run | Selects and runs a command. |
| Request / Response | Messages. **D** decodes and **V** opens [CMP Message](CMP_INFO_DLG_EN.md). |
| Clear All / Close | Clears all fields or closes the dialog. |

## How to Issue a Certificate (IR)

1. Enter the **CMP URL** and **CA Cert**.
2. Enter the **Ref Num**, **Auth Code**, and **Subject DN**.
3. Select **IR** and **Run**.

## Example

**Get your first certificate (IR)**

1. Select **Protocol > CMP client**.
2. Enter the **CMP URL** and choose the **CA Cert**.
3. Enter the **Ref Num** and **Auth Code** from the CA.
4. Enter the **Subject DN** or select **Make DN**.
5. Select **IR** and **Run**. The response contains your new certificate.

**Renew the certificate (KUR)**

1. Select your current **Certificate** and **Private Key**.
2. Select **KUR** and **Run**.

## Tips and Troubleshooting

- Use **GENM** first to check that the CMP server works and to get CA certificates.
- Select **V** on the response to read the message details.
- An error in the response usually explains the reason, such as a wrong auth code.

## Related Guides

- [CMP Message](CMP_INFO_DLG_EN.md)
- [Certificate Manage](CERT_MAN_DLG_EN.md)
- [KeyPair Manage](KEY_PAIR_MAN_DLG_EN.md)
