# C2PA Trust List and C2PA TSA Trust List

This folder contains the two trust lists of the C2PA Conformance Program:

| List | Contents | JSON (current) | PEM (deprecated) |
|------|----------|----------------|------------------|
| C2PA Trust List | Certification Authorities that issue C2PA Claim Signing Certificates to conforming Generator Products | `C2PA-TRUST-LIST.json` | `C2PA-TRUST-LIST.pem` |
| C2PA TSA Trust List | Certification Authorities that issue time-stamping certificates to Time-Stamping Authorities (TSAs) | `C2PA-TSA-TRUST-LIST.json` | `C2PA-TSA-TRUST-LIST.pem` |

> [!IMPORTANT]
> **The PEM files are deprecated.** The JSON files are the authoritative publication format of both trust lists. New implementations should consume the JSON files, and existing implementations should migrate to them. The PEM files are still published for backwards compatibility but will be removed in a future release of the Conformance Program. The removal date will be announced here.

## Why the JSON format

The PEM files are a flat bundle of the certificates that are currently trusted. They cannot express:

- **Certificates that are no longer trusted.** When a certificate is untrusted it is simply dropped from the PEM file, so a consumer cannot tell a removed CA apart from one that was never listed. The JSON lists keep it, with status `untrusted` and the time from which it applies.
- **When a status started.** Each JSON entry has a `StatusStartingTime`, which a validator needs to judge signatures made before a status change.
- **List freshness.** The JSON lists carry a sequence number, an issue date and the date of the next scheduled update.
- **Who operates the CA.** The JSON lists name the trusted entity and give its postal address, contact and information URI.

## JSON format

Both lists are a *List of Trusted Entities* (LoTE) as defined by [ETSI TS 119 602](https://www.etsi.org/deliver/etsi_ts/119600_119699/119602/), version 1.1.1. C2PA constrains the ETSI schema with the C2PA trust list extensions. The schemas are in this repository:

- [`schemas/trust-list/c2pa-trust-list-extensions.schema.json`](../schemas/trust-list/c2pa-trust-list-extensions.schema.json): C2PA extensions, which reference the ETSI schema
- [`schemas/trust-list/ETSI-TS-119-602-schemas/`](../schemas/trust-list/ETSI-TS-119-602-schemas/): ETSI TS 119 602 v1.1.1 JSON schemas

### Structure

```
LoTE
├── ListAndSchemeInformation        Metadata about the list itself
│   ├── LoTESequenceNumber          Increases with every published version
│   ├── ListIssueDateTime           When this version was issued
│   ├── NextUpdate                  When the next version is due at the latest
│   └── SchemeName, SchemeOperatorName, SchemeInformationURI, ...
└── TrustedEntitiesList[]           One entry per organization (trusted entity)
    ├── TrustedEntityInformation    TEName, TEAddress, TEInformationURI
    └── TrustedEntityServices[]     One entry per CA certificate
        ├── ServiceInformation
        │   ├── ServiceName
        │   ├── ServiceDigitalIdentity.X509Certificates[].val   Base64 DER certificate
        │   ├── ServiceStatus       trusted / untrusted (see below)
        │   └── StatusStartingTime  ISO-8601 UTC timestamp
        └── ServiceHistory[]        Optional: previous statuses of this service
```

### Service status

`ServiceStatus` takes one of two values:

| Value | Meaning |
|-------|---------|
| `http://c2pa.org/conformance/trust-list/trusted` | The certificate is a trust anchor from `StatusStartingTime` onwards (the date it was added to the list). |
| `http://c2pa.org/conformance/trust-list/untrusted` | The certificate stopped being a trust anchor at `StatusStartingTime`. |

These dates are set by the Conformance Program and can differ from the certificate's own `notBefore` and `notAfter` dates.

### Consuming the lists

Validators should:

1. Use only the certificates whose current `ServiceStatus` is `trusted` as trust anchors.
2. Take `StatusStartingTime` into account when deciding whether a signature was made while its CA was trusted.
3. Refresh the lists regularly and treat a local copy as stale once `NextUpdate` has passed. Use `LoTESequenceNumber` to detect a newer version.

A detached JSON Web Signature over each JSON list (`*.json.jws`) will be published alongside it. Verification instructions will be added here at that point.

### Migrating from the PEM files

If your software only accepts a PEM bundle of trust anchors, generate one from the JSON list rather than downloading the deprecated PEM file. This script prints the certificates that are currently trusted, in PEM format:

```python
#!/usr/bin/env python3
"""Print the trusted certificates of a C2PA JSON trust list as a PEM bundle."""
import json
import sys
import textwrap

TRUSTED = "http://c2pa.org/conformance/trust-list/trusted"

with open(sys.argv[1], encoding="utf-8") as f:
    lote = json.load(f)["LoTE"]

for entity in lote["TrustedEntitiesList"]:
    for service in entity["TrustedEntityServices"]:
        info = service["ServiceInformation"]
        if info["ServiceStatus"] != TRUSTED:
            continue
        for cert in info["ServiceDigitalIdentity"]["X509Certificates"]:
            print("-----BEGIN CERTIFICATE-----")
            print("\n".join(textwrap.wrap(cert["val"], 64)))
            print("-----END CERTIFICATE-----")
```

Usage:

```sh
python3 trust-list-to-pem.py C2PA-TRUST-LIST.json > c2pa-trust-anchors.pem
python3 trust-list-to-pem.py C2PA-TSA-TRUST-LIST.json > c2pa-tsa-trust-anchors.pem
```

A PEM bundle loses the status times and the untrusted entries described above. Use it only where your software cannot read the JSON list.
