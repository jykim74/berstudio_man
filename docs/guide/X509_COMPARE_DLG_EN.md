---
title: "BERStudio X509 Compare - Compare Certificates, CRLs, and CSRs"
description: "Compare two X.509 certificates, CRLs, or CSRs field by field with BERStudio X509 Compare."
---

# X509 Compare

The **X509 Compare** dialog compares two certificates, CRLs, or CSRs field by field. Open it from **Service > X509 Compare**.

![BERStudio X509 Compare dialog with A and B paths and the comparison result](../images/x509_compare_dlg.png)

*Figure 1. X509 Compare dialog.*

## What It Does

**X509 Compare** compares two certificates, CRLs, or CSRs **by field name** (for example Subject, Validity, Extensions). It is easier to read than a byte-level compare. Use it to check what changed when a certificate was renewed.

## Controls

| Control | Description |
| --- | --- |
| Comparison target | Certificate, CRL, or CSR. |
| Auto-detect X.509 type | Detects the type automatically. |
| A Path / B Path | Files to compare. **V** views and **D** decodes each file. |
| Compare | Compares the two files. The result shows each field. |
| Show Value | Shows the values of the selected field. |
| BER Compare | Opens [BER Compare](BER_COMPARE_DLG_EN.md) with the same files. |
| Clear / Close | Clears the dialog or closes it. |

## How to Compare

1. Select the **A Path** and **B Path** files.
2. Select **Compare**.
3. Select a field to see both values.

## Example

**Compare an old and a new certificate**

1. Select **Service > X509 Compare**.
2. Keep **Auto-detect X.509 type** selected.
3. Select the old certificate in **A Path** and the new one in **B Path**.
4. Select **Compare**. Fields that differ (for example serial number and validity) are marked.
5. Select a field and **Show Value** to see both values.

## Tips and Troubleshooting

- Both files must be the same type (two certificates, two CRLs, or two CSRs).
- Select **BER Compare** for a byte-level check.

## Related Guides

- [BER Compare](BER_COMPARE_DLG_EN.md)
- [Certificate Information](CERT_INFO_DLG_EN.md)
