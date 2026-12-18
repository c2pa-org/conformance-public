# C2PA Conformance Program Public Repository

## Documents
The documents governing the current version of the C2PA Conformance Program are available in `docs/` under the corresponding Conformance Program version. 

## C2PA Conforming Products List (CPL)
The C2PA Conforming Products List is under the `conforming-products` directory.

## C2PA Trust List and C2PA TSA Trust List
The C2PA Trust List and the C2PA TSA Trust List are under the `trust-list` directory.

The folder contains the two trust lists of the C2PA Conformance Program:

| List | Contents | JSON (current) | PEM (deprecated) |
|------|----------|----------------|------------------|
| C2PA Trust List | Certification Authorities that issue C2PA Claim Signing Certificates to conforming Generator Products | `C2PA-TRUST-LIST.json` | `C2PA-TRUST-LIST.pem` |
| C2PA TSA Trust List | List of trusted Time-Stamping Authorities (TSAs) | `C2PA-TSA-TRUST-LIST.json` | `C2PA-TSA-TRUST-LIST.pem` |

> Important:
**The PEM files are deprecated.** The JSON files are the authoritative publication format of both trust lists. New implementations should consume the JSON files, and existing implementations should migrate to them. The PEM files are still published for backwards compatibility but will be removed in a future release of the Conformance Program. The removal date will be announced here.


### Trust List and TSA Trust List JSON format

Both lists are a *List of Trusted Entities* (LoTE) as defined by [ETSI TS 119 602](https://www.etsi.org/deliver/etsi_ts/119600_119699/119602/), version 1.1.1. C2PA constrains the ETSI schema with the C2PA trust list extensions. The schemas are in this repository:

- [`schemas/trust-list/c2pa-trust-list-extensions.schema.json`](../schemas/trust-list/c2pa-trust-list-extensions.schema.json): C2PA extensions, which reference the ETSI schema
- [`schemas/trust-list/ETSI-TS-119-602-schemas/`](../schemas/trust-list/ETSI-TS-119-602-schemas/): ETSI TS 119 602 v1.1.1 JSON schemas

#### Structure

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

#### Service status

`ServiceStatus` takes one of two values:

| Value | Meaning |
|-------|---------|
| `http://c2pa.org/conformance/trust-list/trusted` | The certificate is a trust anchor from `StatusStartingTime` onwards (the date it was added to the list). |
| `http://c2pa.org/conformance/trust-list/untrusted` | The certificate stopped being a trust anchor at `StatusStartingTime`. |

These dates are set by the Conformance Program and can differ from the certificate's own `notBefore` and `notAfter` dates.

#### Consuming the Trust List and TSA Trust lists

Validators should:

1. Use only the certificates whose current `ServiceStatus` is `trusted` as trust anchors.
2. Take `StatusStartingTime` into account when deciding whether a signature was made while its CA was trusted.
3. Refresh the lists regularly and treat a local copy as stale once `NextUpdate` has passed. Use `LoTESequenceNumber` to detect a newer version.
