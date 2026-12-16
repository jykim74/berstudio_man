---
title: "BERStudio PDF Signer - Sign and Verify PDF (PAdES, DSS, DocTimeStamp)"
description: "Sign and verify PDF documents, add timestamps, DSS, VRI, and document timestamps, and encrypt or decrypt PDFs with BERStudio PDF Signer."
---

# PDF Signer

The **PDF Signer** signs and verifies PDF files. It also adds long-term validation data (DSS, VRI, DocTimeStamp) and encrypts PDFs. Open it from **Service > PDF Signer**.

![BERStudio PDF Signer dialog](../images/pdf_signer_dlg.png)

*Figure 1. PDF Signer dialog.*

## What It Does

A PDF signature is stored inside the PDF file. It covers a byte range of the file, so any later change is detected. For long-term validity, a PDF can also include:

- **Timestamp**: proves when the document was signed.
- **DSS** (Document Security Store): certificates, CRLs, and OCSP responses needed to verify later.
- **VRI**: validation data linked to a specific signature.
- **DocTimeStamp**: a timestamp on the whole document.

## Controls

| Control | Description |
| --- | --- |
| PDF Path / Find | Source PDF. |
| Get PDF Information | Reads the PDF and its signatures. |
| Source PDF Password | Password of an encrypted PDF. |
| Information / DSS DocTimeStamp / Path Tree | PDF details, DSS data, and certificate path. **Make Path** builds the path. |
| Destination PDF | Output file. **⬆** copies the source path. |
| Clear All / Close | Clears all fields or closes the dialog. |

## Signature Tab

| Control | Description |
| --- | --- |
| Name / Use Subject DN | Signer name, or the certificate subject. |
| Reason / Location / ContactInfo / Date Time | Signature labels. |
| Use Timestamp / TSP | Adds a signature timestamp. |
| DSS / VRI / DocTimeStamp | Adds validation data and a document timestamp when signing. |
| Add DSS / Add DSS VRI / Add DocTSP | Adds these to an already signed PDF. |
| Compress | Compresses the output. |
| Sign | Signs the PDF. |

## Verification Tab

**Verify**, **Verify Chain**, **Verify DSS**, **Verify VRI**, and **Verify DocTSP** check the signature and its data. **View Signer**, **View CMS**, **Export CMS**, and **Export ByteRange** show or save signature data.

## Encryption Tab

**Encrypt** or **Decrypt** the PDF with a password.

## How to Sign a PDF

1. Select the PDF with **Find**.
2. Enter the signature labels.
3. Select **Use Timestamp** and **DSS** if needed.
4. Set the **Destination PDF**.
5. Select **Sign** and choose a certificate.

## Example

**Sign a PDF with a timestamp**

1. Select **Service > PDF Signer**.
2. Select the PDF with **Find** and select **Get PDF Information**.
3. On the **Signature** tab, enter the **Reason** and **Location**, or select **Use Subject DN**.
4. Select **Use Timestamp** and set the TSA with **TSP**.
5. Enter the **Destination PDF** path.
6. Select **Sign** and choose your certificate.

**Verify a signed PDF**

1. Open the signed PDF and select **Get PDF Information**.
2. Open **Verification** and select **Verify**, then **Verify Chain**.

## Tips and Troubleshooting

- Keep the original PDF. Signing creates a new file.
- If the PDF is password-protected, enter **Source PDF Password** first.
- Select **Make Path** to see the signer's certificate chain.

## Related Guides

- [Document Signer](DOC_SIGNER_DLG_EN.md)
- [TSP Client](TSP_CLIENT_DLG_EN.md)
- [Certificate Path Validation](CERT_PVD_DLG_EN.md)
