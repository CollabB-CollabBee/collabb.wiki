# Verify a Certificate

This page explains how to verify certificates issued by the Certification of Collaboration programme.

All certificates are publicly registered, digitally signed, and independently verifiable.

---

## Verification Overview

Each certificate contains:

- Certificate Code
- Issue Date
- QR Code
- Digital Signature
- Issuer Information

The QR code links directly to the certificate's public registry record hosted on GitHub.

---

## Certificate Code Standard

Certificate codes follow this format:

```
CC-YYYY-NNNN
```

Where:

| Component | Description |
|------------|------------|
| CC | Certification of Collaboration |
| YYYY | Year of issuance |
| NNNN | Sequential certificate number |

### Examples

```
CC-2026-0001
CC-2026-0012
CC-2026-0147
```

Certificate codes are unique and are never re-issued.

---

## QR Code Verification

Each certificate contains a QR code.

The QR code directs the recipient to the certificate's official registry entry.

Example:

```
https://github.com/ORG/Certificate-Registry/issues/147
```

After scanning:

1. Confirm the GitHub page exists.
2. Verify the Certificate Code matches.
3. Verify the Issue is marked as Active.
4. Confirm the information matches the certificate being presented.

---

## Public Certificate Registry

Certificates are publicly registered through GitHub Issues.

Each registry entry contains:

- Certificate Code
- Certificate Title
- Issue Date
- Certificate Status
- Verification Hash
- Digital Signature

The registry serves as the authoritative source for certificate verification.

---

## Digital Signature Verification

Every certificate is digitally signed.

The signature proves that:

- The certificate was issued by the Certification of Collaboration.
- The contents have not been altered.
- The certificate remains authentic.

A certificate with a modified signature should be considered invalid.

---

## Public Key

The public verification key is published at:

```
https://github.com/ORG/Certificate-Registry/blob/main/public-key.asc
```

Anyone may use this key to independently verify certificate signatures.

---

## Verification Procedure

### Step 1

Locate the Certificate Code.

Example:

```
CC-2026-0147
```

### Step 2

Scan the QR code.

### Step 3

Open the linked GitHub registry entry.

### Step 4

Confirm the Certificate Code matches the certificate.

### Step 5

Confirm the certificate status is:

```
ACTIVE
```

### Step 6

Verify the digital signature using the published public key.

---

## Certificate Status Values

### ACTIVE

The certificate is valid and recognised.

### REVOKED

The certificate was previously issued but is no longer valid.

### SUPERSEDED

The certificate has been replaced by a newer version.

### ARCHIVED

The certificate is retained for historical purposes.

---

## Privacy

To protect certificate holders:

- Full personal records are not published.
- Contact information is never disclosed.
- Only information required for verification is made public.
- Registry entries contain the minimum data necessary to establish authenticity.

---

## Reporting Concerns

If you believe a certificate has been forged, altered, or misused, please open an issue in the certificate registry repository.

---

## Related Pages

- [[Home](https://github.com/CollabB-CollabBee/collabb/wiki)
- [Certificate Registry](https://github.com/CollabB-CollabBee/collabb/wiki/02-Certificate-Registry)
- [Issuance Process](https://github.com/CollabB-CollabBee/collabb/wiki/04-Issuance-Process)
- [Certificate Standards](https://github.com/CollabB-CollabBee/collabb/wiki/06-Certificate-Standards)
- [Revocations](https://github.com/CollabB-CollabBee/collabb/wiki/07-Revocations)
- [FAQ](https://github.com/CollabB-CollabBee/collabb/wiki/08-FAQ)