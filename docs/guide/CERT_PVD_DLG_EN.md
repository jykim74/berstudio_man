---
title: "BERStudio Certificate Path Validation - X.509 Chain and CRL Check"
description: "Build an X.509 certificate chain, validate a certificate path, check policies, and verify CRLs with BERStudio."
---

# Certificate Path Validation

The **Certificate Path Validation** dialog builds a certificate chain and validates it. Open it from **Cryptography > Certificate Path Validation**.

![BERStudio Certificate Path Validation dialog with trust certificates, CRL, path list, flag options, and target certificate](../images/cert_pvd_dlg.png)

*Figure 1. Certificate Path Validation dialog.*

## What It Does

A certificate is trusted only if there is a valid **chain** from it to a trusted root CA: end-entity certificate → intermediate CA → root CA. **Path validation** checks every certificate in this chain: signatures, validity dates, and (optionally) revocation with CRLs and certificate policies.

## Controls

| Control | Description |
| --- | --- |
| Use TrustList / Trust List | Uses the trust list in Certificate Manage. |
| TrustCert / UntrustCert / CRL | Trust anchor, intermediate certificates, and CRL. **Find** selects a file; **Add** selects from CertMan. |
| Include CertMan CA / CRL | Adds CertMan CA certificates or CRLs. |
| VerifyCert / VerifyCRL | Verifies a single certificate or CRL. |
| At Time | Validates at a given date and time. |
| Make Path / Clear Path | Builds or clears the chain. |
| Path List / Path Tree | The built chain. Double-click to view details. |
| Flag Options | `CRLCheck`, `CRLCheckAll`, `X509Strict`, `PolicyCheck`, `PartialChain`, `TrustedFirst`, and more. |
| Param | Extra parameters such as Policy, Purpose, Depth, HostName, Email, IP. |
| Certificate | Target certificate. **L** selects it from CertMan. |
| Policy Check / Path Validation | Runs the check. |
| Clear All Data / Close | Clears all fields or closes the dialog. |

## How to Validate

1. Select the target **Certificate**.
2. Select **Use TrustList** or a **TrustCert**.
3. Add **UntrustCert** and **CRL** if needed.
4. Select **Make Path** to check the chain.
5. Set the flags and select **Path Validation**.

## Example

**Validate a server certificate**

1. Select **Cryptography > Certificate Path Validation**.
2. In **Certificate**, select the server certificate with **Find**.
3. Select **Use TrustList** (or choose the root CA in **TrustCert**).
4. Add the intermediate CA in **UntrustCert**.
5. Select **Make Path**. The chain appears in **Path Tree**.
6. To check revocation, add the CRL and select **CRLCheck**.
7. Select **Path Validation** and read the result.

## Tips and Troubleshooting

- If the path is not built, the intermediate CA is probably missing.
- Turn on online import in **Settings** to download CA certificates and CRLs automatically.
- Use **At Time** to check a certificate at a past date (for example, when a document was signed).
- Select **PartialChain** if you trust an intermediate CA directly.

## Related Guides

- [Certificate Information](CERT_INFO_DLG_EN.md)
- [Certificate Manage](CERT_MAN_DLG_EN.md)
- [OCSP Client](OCSP_CLIENT_DLG_EN.md)
