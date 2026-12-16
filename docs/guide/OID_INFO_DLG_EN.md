---
title: "BERStudio OID Information - ASN.1 Object Identifier Lookup"
description: "Look up an ASN.1 OID by dotted number, hex encoding, short name, long name, or NID with BERStudio."
---

# OID Information

The **OID Information** dialog looks up an Object Identifier (OID). Open it from **Tool > OID Information**.

![BERStudio OID Information dialog showing OID, OID Hex, short name, long name, and NID](../images/oid_info_dlg.png)

*Figure 1. OID Information dialog.*

## What It Does

An **OID** (Object Identifier) is a unique number that names an algorithm, an attribute, or an extension. For example, `1.2.840.113549.1.1.11` means `sha256WithRSAEncryption`. In BER data you only see the encoded bytes (`06 09 2A 86 48 86 F7 0D 01 01 0B`). **OID Information** converts between the dotted number, the encoded bytes, and the names.

## Controls

| Control | Description |
| --- | --- |
| Input type | **OID**, **OIDValueHex**, **OIDHex**, **ShortName**, **LongName**, or **Nid**. |
| Input | The value to look up. |
| OID | Dotted-decimal OID, for example `1.2.840.113549.1.1.1`. |
| OID Value Hex | Encoded OID value bytes (without tag and length). |
| OID Hex | Full BER encoding, including tag `06` and length. |
| Short Name / Long Name | Names such as `rsaEncryption`. |
| Nid | Internal numeric ID. |
| Clear / Close | Clears the results or closes the dialog. |

## How to Look Up

1. Select the input type.
2. Enter the value. The results appear as you type.

Unknown OIDs show only the encoded values.

## Example

**Find the name of an OID**

1. Select **Tool > OID Information**.
2. Select **OID** and enter `2.5.4.3`.
3. **Short Name** shows `CN` and **Long Name** shows `commonName`.

**Find the OID of a name**

1. Select **ShortName** and enter `rsaEncryption`.
2. **OID** shows `1.2.840.113549.1.1.1` and **OID Hex** shows `06092A864886F70D010101`.

## Tips and Troubleshooting

- **OID Hex** includes the tag `06` and the length. **OID Value Hex** is only the value bytes.
- If the names are empty, BERStudio does not know this OID. You can add OIDs with an OID config file in **Settings > Advanced**.

## Related Guides

- [Content Help](CONTENT_MAIN_EN.md)
- [Find](FIND_DLG_EN.md)
- [Settings](SETTINGS_DLG_EN.md)
