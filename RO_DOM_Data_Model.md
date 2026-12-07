# Romanian Certificate of Domicile — Data Model

**Companion to `RO_DOM.md`, the Romanian Certificate of Domicile Rulebook. Accompanies version 0.1 of that document.**

**Author:** Ministerul Afacerilor Interne, Direcția Generală pentru Evidența Persoanelor<br>
**Version:** 0.1 — 12 December 2026<br>
**Feedback:** feedback.dgeprulebook@mai.gov.ro<br>
**Status:** **Not normative.** `RO_DOM.md` governs; where this document and the Rulebook differ, the Rulebook prevails and this document is to be corrected.

---

## Status of this document

This document states the data model of the electronic certificate of domicile: what the attestation contains, how each attribute is encoded in the [SD-JWT VC] format, and what a complete attestation looks like.

Every requirement stated here is taken from `RO_DOM.md`, the Romanian Certificate of Domicile Rulebook, and each table cites the provision it derives from. **`RO_DOM.md` governs. Where this document and the Rulebook differ, the Rulebook prevails and this document is to be corrected.**

**Part of the Rulebook is not yet settled, and this document says where.** Nine matters are marked **UNDER REVIEW** in `RO_DOM.md`. One, Section 2.6 of the Rulebook (RO_DOM_17), is withdrawn in full. In four, a particular value is withdrawn from a provision that otherwise remains in force. In four, the rule stated may change; one of these is the whole of Chapter 4 of the Rulebook. **Chapter 4 of the Rulebook is not part of the current version.** Where this document cites that chapter or one of its provisions, RO_DOM_23 to RO_DOM_28, the citation is marked as under review, and describes the provision as it is drafted.

The Rulebook marks an unsettled matter **UNDER REVIEW — N*n*** in three forms, set out in its Section 1.3: the content is withdrawn; or the rule stands and may change; or a single value inside a provision that remains in force is unsettled. This document uses two markings of its own, which map onto those three:

- **WITHDRAWN — N*n*** means the Rulebook provision behind the statement carries no content and **binds nothing**. This is the Rulebook's first form.
- **UNDER REVIEW — N*n*** means the rule stated here is the Rulebook's position and may change, or that the provision is in force while a single value in it is not yet fixed. These are the Rulebook's second and third forms; where only a value is unsettled the text says so.

**The markings in `RO_DOM.md` are authoritative**; this document does not keep its own list. **What is settled** is the whole of the attribute set and its structure: the encoding, the `vct`, every claim name, their types, the selective-disclosure rule in RO_DOM_19, the string-value rule in RO_DOM_06, the members of `domicile_address`, and the revocation mechanism. What is not settled is a set of **values**: the format of the attestation identifier, the URLs, and the technical validity period and batch size; together with four rules that may change: the administrative validity period, the rounding of the technical instants to the hour, the grounds of revocation, and Chapter 4 of the Rulebook — issuance, device binding, technical attestations and presentation.

**This document gives no reasons.** For the requirement and its wording, see `RO_DOM.md`. For why a value was chosen, why an attribute is carried or declined, and what the alternatives would have cost, see `Rationale.md`.

The example in Section 3 is illustrative, and illustrates values that are in part unsettled. **Its salts, disclosures and digests are real**: every digest is the SHA-256 of the disclosure printed beside it. **The certificate, its digest, `vct#integrity` and the signature are illustrative**, and cannot be recomputed.

---

## 1 What the certificate of domicile contains

A **logical certificate of domicile** is the attestation of the User's domicile that DGEP issues for an administrative validity period of four years, ending earlier where the User's identity document or the PID presented at issuance expires earlier (RO_DOM_14; **UNDER REVIEW — N1**). A **technical attestation** is an individual signed data structure carrying those attributes, issued to a Wallet Unit with its own, shorter, technical validity period (**UNDER REVIEW — N7**).

**RNEP is the only source of every attribute value** (RO_DOM_04). DGEP populates no attribute from another register, none from data the User asserts, and none from the PID the User presents at issuance: the PID identifies the record, and the record supplies the values. The expiry date of the PID only limits `expiry_date` (RO_DOM_14). **The CEI is not a source either**; where the domicile held on its chip differs from RNEP, RNEP governs.

**The attestation is a PuB-EAA** (RO_DOM_02), and carries what Annex VII of the European Digital Identity Regulation requires of one. It carries data taken from RNEP, and is not the electronic form of any document DGEP issues on paper or electronically (§2.1 of the Rulebook).

**Every logical certificate of domicile is offered in one format**, [SD-JWT VC] (RO_DOM_03), and is presented through [OpenID4VP] in remote presentation flows (RO_DOM_28, Chapter 4, under review).

**A Wallet Unit holds at most one valid logical certificate of domicile** (RO_DOM_01). Issuing a new one to the same Wallet Unit revokes the earlier one.

**A certificate is not updated when the record in RNEP changes** (RO_DOM_26, Chapter 4, under review). The User requests a new one, and its issuance revokes the earlier one in the same Wallet Unit (RO_DOM_34, ground (d)).

**It is issued only to a Romanian citizen with a domicile in Romania** (RO_DOM_05). It is not issued where RNEP records no domicile in Romania, or a domicile whose validity has ended.

### 1.1 The complete attribute set

| Group | Attributes | Provision |
|---|---|---|
| Mandatory attributes — the subject | `family_name`, `given_name`, `birth_date` | §2.2 of the Rulebook, RO_DOM_07 |
| Mandatory attribute — the domicile | `domicile_address`, with the members `full_address`, `country`, `county` and `county_locality` always present | RO_DOM_08 |
| Conditional attributes | `sector`, within `county_locality` of `domicile_address`, in Bucharest only; `domicile_established_date` | RO_DOM_08, RO_DOM_09 |
| Mandatory metadata | `category`; the issuer's name, country and registration identifier; the attestation identifier; `issuance_date` and `expiry_date`; the technical validity period; the location of the signing certificate; the status reference | §2.5 of the Rulebook, RO_DOM_11 to RO_DOM_16, Chapter 6 |
| Optional metadata | None settled. Section 2.6 of the Rulebook is **WITHDRAWN — N4** | RO_DOM_17 |

### 1.2 What the certificate of domicile does not contain

| Not carried | Declined by |
|---|---|
| The first names of the User's parents | RO_DOM_10 |
| The place of birth | RO_DOM_10 |
| The type, series and number of the identity document | RO_DOM_10 |
| The CNP | RO_DOM_10 |
| Any residence, its address and its dates | RO_DOM_10; §1.1 of the Rulebook |
| A postal code | RO_DOM_10 — RNEP holds none |
| The street, house number, building, entrance, floor and apartment as values of their own — they appear only within `full_address` | RO_DOM_08, RO_DOM_10 |
| The proof-of-address document, and any earlier domicile | RO_DOM_10 |
| `issuing_authority`, `issuing_country` and `iss_reg_id` as claims | RO_DOM_12 — the qualified certificate carries them |
| `sub` | §3.2.2 of the Rulebook |

**The attestation carries no persistent identifier of the User.** It identifies the User by name and date of birth, and its own identifier is random and differs between technical attestations (RO_DOM_13).

### 1.3 The domicile

`domicile_address` carries the domicile of record in RNEP as a set of members, each a string (RO_DOM_08). Every member except `country` is taken from RNEP as recorded there, and RO_DOM_06 governs its value; `full_address` is `România, ` followed by the address as recorded in RNEP, the country name being the only part DGEP adds.

| Member | Value | Presence |
|---|---|---|
| `full_address` | The whole address, including the country, county and locality: `România, ` followed by the address as recorded in RNEP: `România, Jud.Cluj, Mun.Cluj-Napoca, Str.Observatorului, Nr.34, Bl.C4, Sc.1, Et.3, Ap.14` | always |
| `country` | `RO` | always |
| `county` | The county, or for Bucharest the Municipality of Bucharest, as recorded in RNEP | always |
| `county_locality` | The county, the sector and the locality together: `county`; `sector`, in Bucharest only; and `locality`, as recorded in RNEP. Presented only as a whole | always |

**The street, house number, block (*bloc*), entrance (*scară*), floor (*etaj*) and apartment (*apartament*) are not members.** Where RNEP records them they appear only within `full_address`. No postal code is carried, RNEP holding none.

**The locality and the sector are presented with the county** (RO_DOM_08). `county_locality` carries the three together and is presented only as a whole, as the note to requirement ARB_30 of the ARF provides; `county` carries the county alone. The address can thus be presented at three levels: the county alone, in `county`; the county with the locality and, in Bucharest, the sector, in `county_locality`; or the whole address, in `full_address`.

**`domicile_established_date`** is the date the domicile was established at that address, where RNEP records it (RO_DOM_09).

---

## 2 SD-JWT VC data model

The Verifiable Credential Type is **`urn:ro:mai:domicile:1`**. It extends no other type. The attestation complies with the *IETF SD-JWT VC Profile* in Section 6.1 of [HAIP], and carries `vct#integrity` over the Type Metadata DGEP publishes (RO_DOM_18, RO_DOM_21).

### 2.1 Claims

| Claim | Type and format | Presence | Disclosable | Provision |
|---|---|---|---|---|
| `family_name` | string, as recorded in RNEP | mandatory | yes | §2.2 of the Rulebook, RO_DOM_06 |
| `given_name` | string, as recorded in RNEP; all given names, including a compound given name, in one value | mandatory | yes | §2.2 of the Rulebook, RO_DOM_06 |
| `birthdate` | string, `YYYY-MM-DD` | mandatory | yes | RO_DOM_07 |
| `domicile_address` | object; see Section 2.3 | mandatory | yes, and each member | RO_DOM_08, RO_DOM_20 |
| `domicile_established_date` | string, `YYYY-MM-DD` | where RNEP records it | yes | RO_DOM_09 |
| `category` | string, `urn:etsi:esi:eaa:eu:pub` | mandatory | no | RO_DOM_11 |
| `jti` | string, random, unique per technical attestation. Format **UNDER REVIEW — N2** | mandatory | no | RO_DOM_13 |
| `adm_nbf` | NumericDate: 00:00:00 on the issuance date, local time of Romania | mandatory | yes | RO_DOM_14, RO_DOM_15 |
| `adm_exp` | NumericDate: 23:59:59 on the expiry date, local time of Romania. The period is set by RO_DOM_14, **UNDER REVIEW — N1** | mandatory | yes | RO_DOM_14, RO_DOM_15 |
| `iat` | NumericDate: the time at which the technical attestation was issued, rounded down to the hour (**UNDER REVIEW — N13**); the same instant as `nbf` | mandatory | yes | §3.2.2 of the Rulebook, RO_DOM_15, RO_DOM_19 |

**Where the claim names come from.** `family_name`, `given_name` and `birthdate` are registered claims of Section 5.1 of [OIDC], and `jti`, `iat` and `iss` of [RFC 7519]. `category`, `adm_nbf` and `adm_exp` are defined by [ETSI TS 119 472-1]. `domicile_address` and `domicile_established_date` are Private Names specific to this type.

### 2.2 Technical claims

| Claim | Carries |
|---|---|
| `iss` | The Credential Issuer Identifier of DGEP, as published in its Credential Issuer metadata (§3.2.2 of the Rulebook). Not disclosable |
| `vct`, `vct#integrity` | The type and the integrity of its Type Metadata. Not disclosable |
| `nbf`, `exp` | The technical validity period, each a whole hour, `nbf` being the beginning of the hour of issuance (RO_DOM_15; the rounding is **UNDER REVIEW — N13**). Its length is **UNDER REVIEW — N7**; it always lies within the administrative validity period (RO_DOM_15) |
| `status` | The entry of this technical attestation in an Attestation Status List, as `status_list` with `idx` and `uri` (RO_DOM_32). The URL is **UNDER REVIEW — N8** |
| `cnf` | The public key this technical attestation is bound to (RO_DOM_25, Chapter 4, under review) |
| `_sd_alg` | `sha-256` |

**The protected header** carries `alg` `ES256`, `typ` `dc+sd-jwt`, and the three parameters RO_DOM_16 requires: `x5u`, the URL of the signing certificate (**UNDER REVIEW — N3**); `x5t#S256`, its SHA-256 digest; and `x5c`, the certificate and its chain without the trust anchor.

**The issuer is not represented by claims.** Because the qualified certificate is carried in `x5c`, [ETSI TS 119 472-1] forbids the claims `issuing_authority`, `issuing_country` and `iss_reg_id`. The first certificate in `x5c` carries the data instead, in its subject field: the name of DGEP in `organizationName`, `RO` in `countryName`, and the registration identifier of DGEP in `organizationIdentifier` (RO_DOM_12). A Relying Party reads them from that certificate once it has validated it.

### 2.3 Selective disclosure

RO_DOM_19 makes selectively disclosable `family_name`, `given_name`, `birthdate`, `domicile_address`, `domicile_established_date`, `adm_nbf`, `adm_exp`, `iat`, and every member of `domicile_address`; and makes `category` and `jti` not disclosable, together with every claim [SD-JWT VC] itself makes non-disclosable.

**A Relying Party checking the administrative validity period asks for `adm_exp`**, which RO_DOM_27 (Chapter 4, under review) requires it to do; the dates are disclosable so that a presentation that does not need them does not carry them.

**`domicile_address` is recursively disclosable.** The claim is hidden behind a digest in the top-level `_sd`, and its disclosure carries an object containing a further `_sd` array holding the digests of its members. A Wallet Unit disclosing any member releases two disclosures: the one for `domicile_address` and the one for the member. **A Relying Party asking only for the county of domicile receives the `domicile_address` disclosure and the `county` disclosure, and nothing else.** One asking for the locality receives the `county_locality` disclosure, which carries the county, the locality and, in Bucharest, the sector together; its members are not disclosable on their own (RO_DOM_19).

| Member of RO_DOM_08 | Member name in [SD-JWT VC] |
|---|---|
| full_address | `full_address` |
| country | `country` |
| county | `county` |
| county_locality | `county_locality`, an object with the members `county`, `sector` (in Bucharest only) and `locality`, none of them selectively disclosable |

---

## 3 SD-JWT VC — worked example

The User in this example was born on 12 February 1978 and has their domicile in Cluj-Napoca, in a block of flats. It is the User of the example in Section 3.2.5 of `RO_DOM.md`.

### 3.1 The attestation as the User sees it

The claim set a Wallet Unit holds after processing every disclosure. This is **not** what is transmitted; DGEP signs Section 3.3 and issues Section 3.5.

```json
{
  "vct": "urn:ro:mai:domicile:1",
  "vct#integrity": "sha256-<type-metadata-digest>",
  "iss": "https://<credential-issuer>",
  "jti": "Vjf_ihTIxRs-I6Ina78yRA",
  "category": "urn:etsi:esi:eaa:eu:pub",
  "iat": 1790845200,
  "nbf": 1790845200,
  "exp": 1793523600,
  "adm_nbf": 1790802000,
  "adm_exp": 1917032399,
  "family_name": "POPESCU",
  "given_name": "IOAN-ANDREI",
  "birthdate": "1978-02-12",
  "domicile_address": {
    "full_address": "România, Jud.Cluj, Mun.Cluj-Napoca, Str.Observatorului, Nr.34, Bl.C4, Sc.1, Et.3, Ap.14",
    "country": "RO",
    "county": "Cluj",
    "county_locality": {
      "county": "Cluj",
      "locality": "Mun.Cluj-Napoca"
    }
  },
  "domicile_established_date": "2015-06-18",
  "status": {
    "status_list": {
      "idx": 690102,
      "uri": "https://<status-list-url>/sd-jwt/1"
    }
  },
  "cnf": {
    "jwk": {
      "kty": "EC",
      "crv": "P-256",
      "x": "Q7W3c3_6_dzBOuGTgsGPLaT_YcnUaZQHsxczF39bW4w",
      "y": "k3AYCEog56rYE5FAU64vXI-abU1VGIBTO0dYkIzvYZI"
    }
  }
}
```

- `nbf` and `exp` are 1 October 2026 at 09:00:00 UTC and 1 November 2026 at the same time, whole hours as RO_DOM_15 requires (**UNDER REVIEW — N13**). The one-month interval is illustrative (**UNDER REVIEW — N7**).
- `adm_nbf` is 30 September 2026 at 21:00:00 UTC — 00:00:00 on 1 October 2026 in Romania — and `adm_exp` is 30 September 2030 at 20:59:59 UTC — 23:59:59 on 30 September 2030 in Romania. The period is four years, as RO_DOM_14 provides; the identity document and the PID of the User of the example expire later.
- `iat` is the time of issuance rounded down to the hour, and so the same instant as `nbf` (RO_DOM_15).
- Every URL is a placeholder and none is an endpoint (**N3**, **N8**); the value of `iss` is fixed by the Credential Issuer metadata of DGEP. `vct#integrity` is illustrative.

### 3.2 Protected header

```json
{
  "alg": "ES256",
  "typ": "dc+sd-jwt",
  "x5u": "https://<signing-certificate-url>",
  "x5t#S256": "<SHA-256 of the signing certificate>",
  "x5c": ["<qualified certificate of DGEP>", "<intermediate certificate>"]
}
```

- **`alg`** is `ES256`, that is ECDSA with P-256 and SHA-256.
- **`typ`** is `dc+sd-jwt`, which [SD-JWT VC] requires.
- **`x5u`** and **`x5t#S256`** locate and identify the qualified certificate supporting the seal, as Annex VII, point (h), and RO_DOM_16 require. **`x5c`** carries that certificate and its chain, without the trust anchor; RO_DOM_16 makes it mandatory, and the profile of [HAIP] resolves the issuer key through it.

The certificate values are elided and are not real. A Relying Party validates the chain against a trust anchor of DGEP from the List of Trusted Entities of PuB-EAA Providers (Chapter 5 of the Rulebook).

### 3.3 Issuer-signed payload

Every attribute about the User, and `iat`, is replaced by a digest. Only the claims marked not disclosable in Section 2 appear in the clear.

```json
{
  "_sd": [
    "2aTOINWE8Ltj54kJe-Qo4KY54gPkGV0BwoeepUWIm9w",
    "IrL4HvK4PNHfZiqQ_VVJgL8ep1zo-B0SwoRYls08doY",
    "JbzIDASWi99r5Wqn_S88xwTZQB70ELIOvTZ5_LxOiro",
    "M_LyQwfKX124I9UVI7m3F9Gc0HDrqRTY-qkAqrwJuLs",
    "QjX8HL5p6iu39p4RmVCthC1TN_74ETlo6MTo69EREBw",
    "g2Cg_1QEOLci6SvVarIKaE46iI17WYp_yLvci_YBZy0",
    "k9Z4RoOHZcuqEhIdt6nClpuNO9XQKCDIRHNqeecrGq4",
    "wychIPBhQzMeso5vyzgCpPUu_AHaRnWiyhC0FjCehJw"
  ],
  "_sd_alg": "sha-256",
  "vct": "urn:ro:mai:domicile:1",
  "vct#integrity": "sha256-<type-metadata-digest>",
  "iss": "https://<credential-issuer>",
  "jti": "Vjf_ihTIxRs-I6Ina78yRA",
  "category": "urn:etsi:esi:eaa:eu:pub",
  "nbf": 1790845200,
  "exp": 1793523600,
  "status": {
    "status_list": {
      "idx": 690102,
      "uri": "https://<status-list-url>/sd-jwt/1"
    }
  },
  "cnf": {
    "jwk": {
      "kty": "EC",
      "crv": "P-256",
      "x": "Q7W3c3_6_dzBOuGTgsGPLaT_YcnUaZQHsxczF39bW4w",
      "y": "k3AYCEog56rYE5FAU64vXI-abU1VGIBTO0dYkIzvYZI"
    }
  }
}
```

The eight digests are the top-level claims. The members of `domicile_address` do not appear here; their digests sit inside its disclosure.

### 3.4 Disclosures

Each disclosure is the base64url encoding, without padding, of a JSON array `[salt, name, value]`. The digest is the base64url encoding of the SHA-256 of the disclosure string.

**The digest is taken over the disclosure string — that is, over the base64url form in the `Disclosure` column — and not over the JSON.** Any row may be checked with:

```
printf '%s' '<disclosure>' | openssl dgst -sha256 -binary | basenc --base64url | tr -d '='
```

The disclosure of `domicile_address`, whose value is itself an object, is shown in Section 3.4.1 as JSON so it can be read, and its base64url form is not printed. To check it, serialise the JSON exactly as shown — on one line, with `", "` between array elements and `": "` after each object key, as in every other disclosure here — then base64url-encode it without padding, then hash that. Reformatting the JSON changes the digest.

#### Top-level claims

| Claim | Salt | Disclosure | Digest |
|---|---|---|---|
| `family_name` | `nmw_t4SbWMXJ3gY3KPeE9A` | `WyJubXdfdDRTYldNWEozZ1kzS1BlRTlBIiwgImZhbWlseV9uYW1lIiwgIlBPUEVTQ1UiXQ` | `M_LyQwfKX124I9UVI7m3F9Gc0HDrqRTY-qkAqrwJuLs` |
| `given_name` | `xnPpxvFogYnzszaR4zmMtQ` | `WyJ4blBweHZGb2dZbnpzemFSNHptTXRRIiwgImdpdmVuX25hbWUiLCAiSU9BTi1BTkRSRUkiXQ` | `k9Z4RoOHZcuqEhIdt6nClpuNO9XQKCDIRHNqeecrGq4` |
| `birthdate` | `e3If97a2PvinPgAC4R9HxQ` | `WyJlM0lmOTdhMlB2aW5QZ0FDNFI5SHhRIiwgImJpcnRoZGF0ZSIsICIxOTc4LTAyLTEyIl0` | `g2Cg_1QEOLci6SvVarIKaE46iI17WYp_yLvci_YBZy0` |
| `domicile_address` | `tKvOcN415_NUsOmj1EHWLA` | *see Section 3.4.1* | `2aTOINWE8Ltj54kJe-Qo4KY54gPkGV0BwoeepUWIm9w` |
| `domicile_established_date` | `6Ro3lemkVSe4EadpkN-XZQ` | `WyI2Um8zbGVta1ZTZTRFYWRwa04tWFpRIiwgImRvbWljaWxlX2VzdGFibGlzaGVkX2RhdGUiLCAiMjAxNS0wNi0xOCJd` | `JbzIDASWi99r5Wqn_S88xwTZQB70ELIOvTZ5_LxOiro` |
| `adm_nbf` | `gRHUpRAPu3BL8FC7bsPcVA` | `WyJnUkhVcFJBUHUzQkw4RkM3YnNQY1ZBIiwgImFkbV9uYmYiLCAxNzkwODAyMDAwXQ` | `wychIPBhQzMeso5vyzgCpPUu_AHaRnWiyhC0FjCehJw` |
| `adm_exp` | `efN4z0wEUl24JmR1Uldvmg` | `WyJlZk40ejB3RVVsMjRKbVIxVWxkdm1nIiwgImFkbV9leHAiLCAxOTE3MDMyMzk5XQ` | `IrL4HvK4PNHfZiqQ_VVJgL8ep1zo-B0SwoRYls08doY` |
| `iat` | `3kmNaKr1zP6sa7kdv7E2TQ` | `WyIza21OYUtyMXpQNnNhN2tkdjdFMlRRIiwgImlhdCIsIDE3OTA4NDUyMDBd` | `QjX8HL5p6iu39p4RmVCthC1TN_74ETlo6MTo69EREBw` |

#### 3.4.1 `domicile_address` and its members

The disclosure of `domicile_address`, before base64url encoding:

```json
["tKvOcN415_NUsOmj1EHWLA", "domicile_address", {"_sd": ["Xp6U40KrjWfBI2BmBCyItLDduszvIvFz-1opewqnsCY", "gso_XhCUB4L7daJwzpSkT55gaFGZ3AoYW0WP_uFKMvQ", "iyJ-8NVx4FkJ0HCBF3NkxjNIUJtzCektv1e4ous931M", "wFe4vgH6HzPoXKUoX36dTVIJO-PTUmbKO2wcnDMATFQ"]}]
```

Its four digests are those of the members below. `county_locality` carries no `sector`, the domicile being not in Bucharest; its members are carried in its own disclosure and have no digest of their own.

| Member | Salt | Disclosure | Digest |
|---|---|---|---|
| `full_address` | `JIdJQgJTvgUV_gLcbUFURQ` | `WyJKSWRKUWdKVHZnVVZfZ0xjYlVGVVJRIiwgImZ1bGxfYWRkcmVzcyIsICJSb23Dom5pYSwgSnVkLkNsdWosIE11bi5DbHVqLU5hcG9jYSwgU3RyLk9ic2VydmF0b3J1bHVpLCBOci4zNCwgQmwuQzQsIFNjLjEsIEV0LjMsIEFwLjE0Il0` | `Xp6U40KrjWfBI2BmBCyItLDduszvIvFz-1opewqnsCY` |
| `country` | `0qY0_ASUBJQkCKc6Et-3tA` | `WyIwcVkwX0FTVUJKUWtDS2M2RXQtM3RBIiwgImNvdW50cnkiLCAiUk8iXQ` | `gso_XhCUB4L7daJwzpSkT55gaFGZ3AoYW0WP_uFKMvQ` |
| `county` | `dmzG3XSBDGtmNBzAnCPEbA` | `WyJkbXpHM1hTQkRHdG1OQnpBbkNQRWJBIiwgImNvdW50eSIsICJDbHVqIl0` | `iyJ-8NVx4FkJ0HCBF3NkxjNIUJtzCektv1e4ous931M` |
| `county_locality` | `zRfmhiYbE9H6qvUX8xinaw` | `WyJ6UmZtaGlZYkU5SDZxdlVYOHhpbmF3IiwgImNvdW50eV9sb2NhbGl0eSIsIHsiY291bnR5IjogIkNsdWoiLCAibG9jYWxpdHkiOiAiTXVuLkNsdWotTmFwb2NhIn1d` | `wFe4vgH6HzPoXKUoX36dTVIJO-PTUmbKO2wcnDMATFQ` |

**A request for the county of domicile releases two disclosures** — `domicile_address` and `county`. A request for the locality releases two — `domicile_address` and `county_locality` — and with them the county and, in Bucharest, the sector. A request for the whole address releases `domicile_address` and `full_address`.

### 3.5 Combined issuance format

DGEP issues the issuer-signed JWT followed by every disclosure, each terminated by `~`:

```
<issuer-signed JWT>~<family_name>~<given_name>~<birthdate>~<domicile_address>~<domicile_established_date>~<adm_nbf>~<adm_exp>~<iat>~<full_address>~<country>~<county>~<county_locality>~
```

All twelve disclosures of Section 3.4 are included at issuance. The issuer-signed JWT is not reproduced, its signature being illustrative.

---

## 4 String values and matching

**Values taken from RNEP are carried exactly as recorded** (RO_DOM_06), encoded in UTF-8. RNEP records names in upper case, with hyphens and Romanian diacritics. `county`, the members of `county_locality`, and `full_address` after the country name DGEP adds, are taken from RNEP and are carried as recorded.

**The values the Rulebook fixes** are `country` and the country name at the start of `full_address` (RO_DOM_08), `category` (RO_DOM_11), and the issuer name and country (RO_DOM_12).

**The letters Ș and Ț occur in two forms.** RNEP holds values written with the comma below (`Ș`, `ș`, `Ț`, `ț`, U+0218 to U+021B) and values written with the cedilla (U+015E, U+015F, U+0162 and U+0163). Each value is carried in the form in which RNEP holds it, and neither form is substituted for the other (RO_DOM_06). `Ă`, `Â` and `Î` are carried as themselves.

**A Relying Party does not refuse the attestation on the ground of case or diacritics**, including the form of Ș or Ț. Where it compares a value against its own record, it normalises both sides by a documented rule rather than requiring a byte-for-byte match (RO_DOM_06).

---

## References

| Reference | Document |
|---|---|
| `RO_DOM.md` | The Romanian Certificate of Domicile Rulebook. Chapter 8 is the reference list for every bracketed citation in this document. |
| `Rationale.md` | The reasoning behind the national decisions in `RO_DOM.md`. |
