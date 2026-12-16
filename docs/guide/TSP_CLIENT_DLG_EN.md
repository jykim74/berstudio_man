---
title: "BERStudio TSP Client - RFC 3161 Time-Stamp Request and Verify"
description: "Create RFC 3161 time-stamp requests, send them to a TSA, and verify time-stamp tokens with the BERStudio TSP Client."
---

# TSP Client

The **TSP Client** requests a time-stamp token from a Time-Stamp Authority (TSA, RFC 3161). Open it from **Protocol > TSP client**.

![BERStudio TSP Client dialog with TSP URL, policy, input, hash, request, and response](../images/tsp_client_dlg.png)

*Figure 1. TSP Client dialog.*

## What It Does

A **time-stamp** proves that data existed at a certain time. The client sends a **hash** of the data to a Time-Stamp Authority (TSA). The TSA returns a signed **time-stamp token** (TST) with the hash and the time. The data itself is never sent.

## Controls

| Control | Description |
| --- | --- |
| TSP URL | TSA server address. |
| Policy | TSA policy OID (optional). |
| Input / Hash | Data to time-stamp and the hash algorithm. |
| Use Nonce | Adds a nonce. |
| Encode | Creates the request. **Auto send** sends it right away. |
| TSP Server requires authorization | **Username** and **Password** for the TSA. |
| Send | Sends the request. |
| Include CertMan certificates in verification | **CA List**, **Certificate**, **Trust List**, **At Time**. |
| Verify / VerifySigned | Verifies the response or the signed token. |
| TST Information / View CMS | Shows the token info or the CMS structure. |
| Clear All / Close | Clears all fields or closes the dialog. |

## How to Get a Time-Stamp

1. Enter the **TSP URL**.
2. Enter the **Input** and select the **Hash**.
3. Select **Encode** and **Send**.
4. Select **Verify** and **TST Information**.

## Example

**Get a time-stamp for text**

1. Select **Protocol > TSP client**.
2. Enter the **TSP URL** of a TSA.
3. Enter the **Input**, for example String `hello`, and select **SHA256**.
4. Select **Use Nonce** and **Encode**, then **Send**.
5. Select **Verify**.
6. Select **TST Information** to see the time and serial number.

## Tips and Troubleshooting

- If the TSA needs a login, enter **Username** and **Password**.
- To trust the TSA certificate, add its CA with **Include CertMan certificates in verification**.
- Some TSAs require a specific **Policy** OID.

## Related Guides

- [Document Signer](DOC_SIGNER_DLG_EN.md)
- [PDF Signer](PDF_SIGNER_DLG_EN.md)
- [CMS Information](CMS_INFO_DLG_EN.md)
