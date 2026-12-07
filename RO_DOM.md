# Romanian Certificate of Domicile Rulebook

**National Attestation Rulebook for the electronic certificate of domicile issued in Romania**

Ministry of Internal Affairs — General Directorate for Persons' Records (DGEP), PuB-EAA Provider and Attestation Scheme Provider<br>
Ministry of Internal Affairs — Directorate-General for Communications and Information Technology (DGCTI), Wallet Provider

**Author:** Ministerul Afacerilor Interne, Direcția Generală pentru Evidența Persoanelor<br>
**Previous authors:** none — this is the first edition of this Rulebook.<br>
**Feedback:** feedback.dgeprulebook@mai.gov.ro<br>
**Rights:** This Rulebook is issued by the Ministry of Internal Affairs. It binds DGEP as the provider of the attestation it describes, and binds a Wallet Provider, a Relying Party or any other party only to the extent that the European Digital Identity Regulation, its Implementing Acts or Romanian law make its provisions applicable to that party. It may be reproduced, translated and quoted in whole or in part, provided the source and the version are stated and the text is not altered.

---

## Version history

| Version | Date | Description |
|---|---|---|
| 0.1 | 12 December 2026 | Phase 1 Draft. |

**EU baseline.** This Rulebook follows version **1.5** of the template for Attestation Rulebooks, dated 8 July 2026. It was assessed against the revision of Annex 2 of the ARF published with ARF release **3.0.0** of 23 July 2026, and against Annex VII of the European Digital Identity Regulation, on **2 October 2026**. The attestation format rests on ETSI TS 119 472-1 **V1.2.1** (2026-02).

**Kind of attestation.** The attestation this Rulebook describes is an **electronic attestation of attributes issued by a public sector body responsible for an authentic source (PuB-EAA)**, within the meaning of Article 3, point (46), and Article 45f of the European Digital Identity Regulation. It is not a PID, a QEAA or a non-qualified EAA.

---

## 1 Introduction

### 1.1 Document scope and purpose

This document is the Romanian Certificate of Domicile Rulebook. It specifies how the electronic certificate of domicile — an attestation of the domicile of a Romanian citizen as recorded in the National Register of Persons — is composed, encoded, issued, presented and revoked within the European Digital Identity Wallet ecosystem.

The attestation carries the domicile of the User as recorded in RNEP. It is not the electronic form of the certificate attesting domicile that DGEP issues under Article 29(3) of [OUG 97/2005], nor of any other document (Section 2.1). It attests **the domicile** of the User: the place where, under Article 87 of the [Civil Code] and Article 27 of [OUG 97/2005], the User has declared their principal home. It does not attest a residence (*reședință*), and no provision of this Rulebook applies to one.

It exists because the Romanian PID carries no address, and because the electronic identity card no longer prints one. A User who needs to prove their domicile to a Relying Party in Romania or in another Member State can present this attestation, alone or together with their PID, from their Wallet Unit.

**Scope of this version.** This version governs the issuance of the attestation to **Romanian citizens whose domicile is in Romania**. RO_DOM_05 states the rule.

This Rulebook does not amend the European Digital Identity Regulation or its Implementing Acts. Where a provision of this Rulebook is inconsistent with that Regulation, with [CIR 2024/2977], [CIR 2024/2979], [CIR 2024/2982] or [CIR 2025/1569], or with Romanian law, those instruments prevail.

### 1.2 Document structure

This Rulebook follows the chapter structure of the [Rulebook template], as requirement ARB_29 in Topic 12 in Annex 2 of the ARF recommends, and adds the national context in Section 1.5.

| Chapter | Content |
|---|---|
| Chapter 1 | Scope, structure, key words, terminology, and the national context in which this Rulebook operates. |
| Chapter 2 | The attributes and metadata of the attestation, independent of encoding. |
| Chapter 3 | Encoding of the attestation in accordance with [SD-JWT VC], in Section 3.2. |
| Chapter 4 | Attestation usage: issuance, device binding, the lifecycle of a technical attestation, and presentation. *Under review; not part of the current version.* |
| Chapter 5 | Trust anchors, notification, registration, and the signing of the attestation. |
| Chapter 6 | Revocation. |
| Chapter 7 | Compliance: with the European Digital Identity Regulation and its Implementing Regulations, the Romanian law on which the attestation rests, and the ARF. |
| Chapter 8 | References. |

**Chapter 4 is not part of the current version.** Only its heading is shown, and it will be added in a next version. Its provisions, RO_DOM_23 to RO_DOM_28, are not stated in this version, and the matters under review in it are marked at its heading. Where this version refers to that chapter or to one of its provisions, the reference is marked as under review where it is made, and describes the provision as it is drafted.

**Companion documents.** Two documents accompany this Rulebook and form no part of it. Neither is normative, and where either differs from this Rulebook, this Rulebook governs.

| Document | Content |
|---|---|
| `Rationale.md` | The reasoning behind the national decisions taken here. |
| `RO_DOM_Data_Model.md` | The data model of the attestation, for implementers: the attributes and claims of Chapters 2 and 3 restated in one place, with a worked example of a complete attestation. |

*Where a provision states which requirement of the ARF, of an Implementing Regulation or of [ETSI TS 119 472-1] it transposes, that statement is kept here rather than in `Rationale.md`, because the conformance claimed in Chapter 7 rests on it.*

### 1.3 Key words

This document uses the capitalised key words 'SHALL', 'SHOULD' and 'MAY' as specified in [RFC 2119], i.e., to indicate requirements, recommendations and options specified in this document.

In addition, 'must' (non-capitalised) is used to indicate an external constraint, i.e., a requirement that is not mandated by this document, but, for instance, by an external document. The word 'can' indicates a capability, whereas other words, such as 'will', and 'is' or 'are' are intended as statements of fact.

In the encoding tables of Section 3.2, the words **MUST**, **MAY** and **MUST NOT** in the *Disclosable* column state whether DGEP makes a claim selectively disclosable, in the terms requirement ARB_30 in Topic 12 in Annex 2 of the ARF uses.

Normative provisions specific to this Rulebook are identified as **RO_DOM_nn**, numbered consecutively in the order in which the document reads. **While this Rulebook is a draft the numbering is closed up whenever a provision is removed**, so an identifier is not stable between draft versions and a cross-reference from outside this document should cite the version it was taken from. From the first published version onwards an identifier will be retired rather than reassigned.

A provision or section marked **UNDER REVIEW** is not settled. It SHALL be read subject to what the marking states, and SHALL NOT be treated as a final national decision. Every such marking carries a number, N*n*, that identifies the matter under review; a number is not reused, so a gap in the sequence marks a matter that has been settled. When a matter is settled, the provision is amended and the marking is removed. Three forms are used.

- Where the marked text reads ***To be established — under analysis***, the content of the provision or section **is withdrawn**. Nothing is required or permitted by it, and it cannot be implemented against or assessed for conformance until it is settled.
- Where the marked text states a rule, that rule is the position of this Rulebook as currently drafted and may be implemented against, but it may change.
- Where the marked text withdraws **a particular value** inside a provision that otherwise remains in force, the provision applies and only that value is unsettled.

**The identifier of a withdrawn provision is reserved within the current draft.** A cross-reference elsewhere in this Rulebook to a provision whose content is withdrawn is a reference to that provision **as it will be settled**, and is not a defect in the cross-reference.

### 1.4 Terminology

This document uses the terminology specified in Annex 1 of the ARF. In particular, a **logical attestation** is the certificate of domicile as the User understands it and sees it in their Wallet Unit, and a **technical attestation** is one of the signed data structures that correspond to it. In addition, the following terms are used with the meanings given below.

| Term | Meaning |
|---|---|
| **Certificate of domicile** | The attestation described by this Rulebook. |
| **Domicile** (*domiciliu*) | The place where a natural person has declared that they have their principal home, under Article 87 of the [Civil Code] and Article 27(1) of [OUG 97/2005]. A person has at most one domicile at a time. |
| **Residence** (*reședință*) | The place where a natural person has declared that they have a secondary home, under Article 88 of the [Civil Code] and Article 30 of [OUG 97/2005]. Out of scope of this Rulebook. |
| **MoIA** | The Ministry of Internal Affairs. |
| **RNEP** | *Registrul Național de Evidență a Persoanelor* — the National Register of Persons, the population register of Romania, administered by DGEP. |
| **CEI** | *Cartea electronică de identitate* — the Romanian electronic identity card. |
| **CNP** | *Cod numeric personal* — the Romanian personal numeric code. |
| **Romanian PID** | Person identification data issued by DGEP under the Romanian PID Rulebook. |
| **UAT** | *Unitate administrativ-teritorială* — a territorial administrative unit: a municipality (*municipiu*), a city (*oraș*) or a commune (*comună*). |
| **RO Wallet** | The Wallet Solution provided by the Ministry of Internal Affairs through DGCTI. |

### 1.5 National context

#### 1.5.1 Legal basis

| Instrument | Subject |
|---|---|
| **[Reg. eIDAS 2]** | Regulation (EU) No 910/2014, as amended by Regulation (EU) 2024/1183. Article 3, point (46), and Article 45f define and govern the PuB-EAA; Annex VII lists what a PuB-EAA contains. |
| **[CIR 2024/2977]** | Commission Implementing Regulation (EU) 2024/2977. Article 4(1), as replaced by [CIR 2026/1731], requires an attestation issued to a Wallet Unit to comply with at least one of the standards in Annex II of [CIR 2024/2979]. |
| **[CIR 2024/2979]** | Commission Implementing Regulation (EU) 2024/2979 on the integrity and core functionalities of European Digital Identity Wallets. Annex II, as replaced by [CIR 2026/1731], makes clauses 2 to 6 of [ETSI TS 119 472-1] applicable, with adaptations, and governs the format and the revocation of the attestation. |
| **[CIR 2024/2982]** | Commission Implementing Regulation (EU) 2024/2982 on protocols and interfaces to be supported by the European Digital Identity Framework, as amended by [CIR 2026/1731], which adds Annex I on issuance and Annex II on presentation. |
| **[CIR 2025/1569]** | Commission Implementing Regulation (EU) 2025/1569 on qualified electronic attestations of attributes and electronic attestations of attributes provided by or on behalf of a public sector body responsible for an authentic source, as amended by [CIR 2026/1735]. Article 3 sets the standards a PuB-EAA Provider complies with, Article 4 governs revocation, Article 5 notification, and Article 8 the catalogue of schemes. |
| **[ARF]** | The Architecture Reference Framework, and in particular Topic 12 in Annex 2, which governs Attestation Rulebooks. |
| **[OUG 97/2005]** | *Ordonanța de urgență a Guvernului* no. 97/2005 on the records, domicile, residence and identity documents of Romanian citizens, republished as amended. Articles 26 to 28 govern the domicile, and Article 29(3) and (4) the certificate attesting domicile. |
| **[Civil Code]** | *Codul civil* (Law no. 287/2009), republished as amended. Articles 86 to 91 govern domicile and residence, and Article 91 their proof. |
| **[HG 295/2021]** | Government Decision no. 295/2021, approving the methodological norms for the application of [OUG 97/2005]. Article 10(3)(c) of those norms lists the domicile data held in RNEP; Article 15 governs the nomenclatures of territorial units and streets. |
| **[HG 220/2006]** | Government Decision no. 220/2006 approving the working norms on obtaining and transmitting abroad civil status certificates and extracts and data on the domicile and residence of persons.  |

#### 1.5.2 Roles and responsibilities

| Entity | Role | Responsibility |
|---|---|---|
| **MoIA — DGEP**<br>*Direcția Generală pentru Evidența Persoanelor* | **PuB-EAA Provider** and **Attestation Scheme Provider** | Administration of RNEP, the authentic source; issuance and revocation of the attestation; correctness and provenance of its attributes; authorship and maintenance of this Rulebook, of the Type Metadata and of the attestation scheme; using the qualified electronic seal; preparation of the information notified under RO_DOM_29. |
| **MoIA — DGCTI**<br>*Direcția Generală pentru Comunicații și Tehnologia Informației* | **Wallet Provider** | Provision and operation of RO Wallet, which is one of the Wallet Solutions to which the attestation is issued. |

**RO_DOM_01** — DGEP SHALL be the sole provider of the attestation described by this Rulebook. No other entity SHALL issue an attestation using the Verifiable Credential Type `urn:ro:mai:domicile:1` defined in Chapter 3.

**This provision further provides that at most one valid logical certificate of domicile SHALL be held by a Wallet Unit.** Where DGEP issues a logical certificate of domicile to a Wallet Unit to which a logical certificate of domicile that has neither expired nor been revoked was issued before, DGEP SHALL revoke the earlier one, in accordance with Chapter 6, on issuing the later.

**RO_DOM_02** — The attestation SHALL be issued by DGEP as a PuB-EAA, in its capacity as the public sector body responsible for RNEP, the authentic source on the basis of which it is issued. It SHALL contain everything Annex VII of the European Digital Identity Regulation requires, and SHALL comply with the requirements of [ETSI TS 119 472-1] for a PuB-EAA, as adapted by Annex II of [CIR 2024/2979].

**RO_DOM_03** — DGEP SHALL offer every logical certificate of domicile in the format specified in [SD-JWT VC], and SHALL NOT issue it in any other format.

*Transposes requirement ISSU_12 in Topic 10 in Annex 2 of the ARF, read with requirements ARB_01 and ARB_02 in Topic 12. ARB_01 lets a Rulebook describing a PuB-EAA specify one or both of the formats specified in [ISO/IEC 18013-5] and in [SD-JWT VC]; and ARB_02 does not require the [ISO/IEC 18013-5] format, on the analysis recorded at the opening of Chapter 3.*

#### 1.5.3 National source registry

**RO_DOM_04** — RNEP SHALL be the sole source of every attribute value of the attestation. DGEP SHALL NOT populate an attribute from any other register, SHALL NOT populate an attribute with data asserted by the User, and SHALL NOT populate an attribute from the PID presented at issuance. The expiry date of that PID limits `expiry_date` under RO_DOM_14, and populates no attribute.

**The CEI is not a source of attribute values.** The domicile address held on the chip of a CEI may lag behind the record in RNEP. Where the two differ, RNEP governs and the attestation carries the RNEP value.

**RO_DOM_05** — DGEP SHALL issue the attestation only to a Romanian citizen whose record in RNEP carries, at the moment of issuance, a domicile in Romania whose validity has not ended. DGEP SHALL NOT issue the attestation where RNEP records that the User has no domicile in Romania, or where RNEP records that the validity of the User's domicile has ended.

---

## 2 Attestation attributes and metadata

### 2.1 Introduction

The attestation attests a single fact — the domicile of the User — together with the data needed to identify the User to whom it refers and the metadata that Annex VII of the European Digital Identity Regulation requires of every PuB-EAA. Sections 2.2 to 2.7 define them independently of any encoding, as requirement ARB_06 in Topic 12 in Annex 2 of the ARF requires. Chapter 3 specifies their encoding. The data identifiers used in this chapter are not necessarily the claim names of the [SD-JWT VC] encoding.

**The attestation is not the electronic form of a document.** It is not the digital version of any document DGEP issues on paper or electronically.

Each table carries a **National provision** column. The levels used are those of [RFC 2119]. The second column below states the presence category each level corresponds to for the purposes of requirement ARB_09 in Topic 12 in Annex 2 of the ARF.

| Level | Presence under ARB_09 | Meaning in this Rulebook |
|---|---|---|
| **SHALL be included** | mandatory | DGEP issues the attribute in every attestation. |
| **SHALL be included where** ⟨condition⟩ | **conditional** | DGEP issues the attribute in every attestation in which the stated condition holds, and in no other. The condition is objective and is determined by the record in RNEP, not by DGEP's discretion. |
| **SHALL NOT be included** | not present | DGEP does not issue the attribute. The reason is stated. |

Inclusion of an attribute in the attestation does not oblige a Relying Party to request it, nor a User to present it.

**RO_DOM_06** — A string value in the attestation that is **taken from RNEP** SHALL be carried exactly as recorded there, encoded in UTF-8. 

**The letters Ș and Ț occur in RNEP in two forms.** RNEP holds values written with the comma below (`Ș`, `ș`, `Ț`, `ț`, U+0218 to U+021B) and values written with the cedilla (`Ş`, `ş`, `Ţ`, `ţ`, U+015E, U+015F, U+0162 and U+0163). DGEP SHALL carry each value in the form in which it is recorded, and SHALL NOT substitute one form for the other.

A Relying Party SHALL NOT refuse the attestation on the ground of the case or the diacritics of a string value, including the form of Ș or Ț. Where it compares such a value against a record of its own, it SHOULD normalise both sides by a documented rule rather than require a byte-for-byte match.

### 2.2 Mandatory attributes

The first three attributes identify the User to whom the attestation refers, as Annex VII, point (c), requires. The fourth is the attested attribute.

| Data Identifier | Definition | Data type | Example value | National provision |
|---|---|---|---|---|
| **family_name** | The current last name or names of the User, as recorded in RNEP. | string | `POPESCU` | **SHALL be included.** RO_DOM_06 governs the value. |
| **given_name** | The current first name or names of the User, as recorded in RNEP. RNEP holds all of a User's given names, including a compound given name, in a single field, and this Rulebook does not decompose it. | string | `IOAN-ANDREI` | **SHALL be included.** RO_DOM_06 governs the value. |
| **birth_date** | The day, month and year on which the User was born. | date | `1978-02-12` | **SHALL be included.** See RO_DOM_07. |
| **domicile_address** | The address of the domicile of the User, as recorded in RNEP. A structure whose members are defined in RO_DOM_08. | structure | See RO_DOM_08 | **SHALL be included.** See RO_DOM_08. |

**RO_DOM_07** — `birth_date` SHALL be taken from the date of birth of record in RNEP. It SHALL NOT be derived from the CNP.

**The date of birth is always complete.** RNEP records the date of birth as a field of its own, and records every date of birth in full, as a year, a month and a day. `birth_date` therefore always carries a complete date, and this Rulebook makes no provision for a date of birth of which a part is unknown.

**RO_DOM_08** — `domicile_address` SHALL be taken from the domicile of record in RNEP, and SHALL carry the following members, and no other.

| Member | Carries | Presence |
|---|---|---|
| `full_address` | The whole address of the domicile as one string, including the country, county and locality: `România, ` followed by the address as recorded in RNEP. | **SHALL be included.** |
| `country` | The fixed value `RO`, the [ISO 3166-1] alpha-2 code of Romania. | **SHALL be included.** |
| `county` | The county (*județ*) in which the domicile lies, as recorded in RNEP; for a domicile in the Municipality of Bucharest, the Municipality of Bucharest, as recorded in RNEP. | **SHALL be included.** |
| `county_locality` | The county, the sector and the locality, together, as a structure with the following members, each a string: `county`, the county as in the member `county`; `sector`, the sector of the Municipality of Bucharest in which the domicile lies, as recorded in RNEP, **included where** the domicile is in the Municipality of Bucharest and in no other case; and `locality`, the locality in which the domicile lies, as recorded in RNEP. | **SHALL be included.** |

Every member is a string, besides `county_locality`, which is a structure of strings. In `full_address`, RO_DOM_06 governs the part taken from RNEP; DGEP adds only the name of the country, before it.

**What the elements of an address mean.** The following table explains the terms used for the elements of an address recorded in RNEP. It defines no member.

| Element | Meaning | Carried |
|---|---|---|
| Country | Romania. It is not recorded in RNEP as an element of the address. | `country`, as the code `RO`, and within `full_address`, as `România` |
| County (*județ*) | The first-level administrative division of Romania. The Municipality of Bucharest is not part of a county and stands in its place. | `county`, within `county_locality`, and within `full_address` |
| Sector | One of the six administrative subdivisions of the Municipality of Bucharest, numbered 1 to 6. | Within `county_locality`, where the domicile is in Bucharest, and within `full_address` |
| Locality | The territorial administrative unit — a municipality (*municipiu*), a city (*oraș*) or a commune (*comună*) — or a locality or village that is a component of one. | Within `county_locality`, and within `full_address` |
| Street | The name of the street, including its type. | Within `full_address` only |
| House number | The number of the building on the street, including any letter or other suffix. | Within `full_address` only |
| Building | The block (*bloc*). | Within `full_address` only |
| Entrance | The entrance or staircase (*scară*). | Within `full_address` only |
| Floor | The floor (*etaj*). | Within `full_address` only |
| Apartment | The apartment (*apartament*). | Within `full_address` only |

**Presenting part of the address.** A locality, and a sector, identify a place only together with the county in which they lie. `county_locality` therefore carries them together with the county, and is presented as a whole: its members are not presented separately. A User can accordingly present the county alone, in `county`; the county together with the locality and, where present, the sector, in `county_locality`; or the whole address, in `full_address`.

*This follows the note to requirement ARB_30 in Topic 12 in Annex 2 of the ARF: claims that must not be disclosed without one another are made members of one JSON object, which is selectively disclosable as a whole while its members are not.*

### 2.3 Optional attributes

The attestation has no optional attributes.

### 2.4 Conditional attributes

| Data Identifier | Definition | Data type | Example value | National provision |
|---|---|---|---|---|
| **domicile_established_date** | The date on which the domicile of the User was established at the address in `domicile_address`, as recorded in RNEP. | date | `2015-06-18` | **SHALL be included where** RNEP records the date. See RO_DOM_09. |

The only conditional element of `domicile_address`, `sector` within its member `county_locality`, is defined in RO_DOM_08.

**RO_DOM_09** — `domicile_established_date` SHALL be the date of establishment of the domicile (*data stabilirii domiciliului*) of record in RNEP for the address carried in `domicile_address`. It SHALL NOT be the date of an earlier domicile.

**RO_DOM_10** — The following data SHALL NOT be included in the attestation:

| Not included | Reason |
|---|---|
| The first names of the User's father and mother | Not needed to identify the User or to attest the domicile. |
| The place of birth of the User | Not needed to identify the User or to attest the domicile. It is carried by the Romanian PID. |
| The type, series and number of the User's identity document | Not needed to attest the domicile. |
| The CNP | Not needed to identify the User. The attestation is issued only on presentation of the Romanian PID (RO_DOM_23, Chapter 4, under review), which carries the CNP, and where a Relying Party needs to establish the identity of the User, the two should be presented together (Section 4.4, under review). |
| Any residence of the User, its address, its establishment date and its expiry date | Out of scope of this Rulebook; see Section 1.1. |
| A postal code | RNEP does not hold one. |
| The street, house number, building, entrance, floor and apartment of the domicile, as values of their own | They are carried only within `full_address`, as RO_DOM_08 provides. |
| Any data of the document on the basis of which the domicile was registered | Not part of the attested fact. |
| Any earlier domicile of the User | The attestation attests the current domicile only. |

### 2.5 Mandatory metadata

| Data Identifier | Definition | Data type | Example value | National provision |
|---|---|---|---|---|
| **category** | The indication that the attestation has been issued as a PuB-EAA, as Annex VII, point (a), requires. | string | `urn:etsi:esi:eaa:eu:pub` | **SHALL be included.** See RO_DOM_11. |
| **issuing_authority** | The name of the public body issuing the attestation, as Annex VII, point (b), requires. | string | `Direcția Generală pentru Evidența Persoanelor` | **SHALL be included**, only in the qualified certificate carried in `x5c`, in the `organizationName` attribute of its subject field. **SHALL NOT be included as a claim.** See RO_DOM_12. |
| **issuing_country** | The [ISO 3166-1] alpha-2 code of the Member State in which the issuing body is established. | string | `RO` | **SHALL be included**, only in the qualified certificate carried in `x5c`, in the `countryName` attribute of its subject field. **SHALL NOT be included as a claim.** See RO_DOM_12. |
| **issuer_registration_identifier** | The registration identifier of the issuing body as stated in the official records, as Annex VII, point (b), requires where one exists. For DGEP, its fiscal identification code. | string | `26362870` — the identifier itself; the qualified certificate carries it in the form RO_DOM_12 requires | **SHALL be included**, only in the qualified certificate carried in `x5c`, in the `organizationIdentifier` attribute of its subject field. **SHALL NOT be included as a claim.** See RO_DOM_12. |
| **attestation_identifier** | A random serial number of the technical attestation, different in every technical attestation DGEP issues. It identifies the attestation, not the User, and is not the number of an identity document. Annex VII, point (f), calls it the attestation identity code. | string | See RO_DOM_13 | **SHALL be included.** See RO_DOM_13. **UNDER REVIEW — N2.** |
| **issuance_date** | The date on which the logical certificate of domicile was issued, and on which its administrative validity period begins. | date | `2026-10-01` | **SHALL be included.** See RO_DOM_14. |
| **expiry_date** | The date on which the administrative validity period of the logical certificate of domicile ends. | date | See RO_DOM_14 | **SHALL be included.** See RO_DOM_14. **UNDER REVIEW — N1.** |
| **technical_validity** | The beginning and end of the technical validity period of the technical attestation, as Annex VII, point (e), requires. | instants | — | **SHALL be included.** See RO_DOM_15 and RO_DOM_26 (Chapter 4, under review). |
| **signing_certificate_location** | The location from which the qualified certificate supporting the qualified electronic seal of the attestation can be downloaded free of charge, as Annex VII, point (h), requires, with the digest of that certificate. | URL and digest | — | **SHALL be included.** See RO_DOM_16. **UNDER REVIEW — N3.** |
| **status** | The location of the service that can be used to enquire about the revocation status of the technical attestation, and its position in that service, as Annex VII, point (i), requires. | structure | — | **SHALL be included.** See Chapter 6. **UNDER REVIEW — N8.** |

**RO_DOM_11** — `category` SHALL contain the exact string `urn:etsi:esi:eaa:eu:pub`.

*Transposes requirement ARB_11 in Topic 12 in Annex 2 of the ARF, and requirements PuB-EAA-5.2.2.3-01 and -02 of [ETSI TS 119 472-1].*

**RO_DOM_12** — The issuing body SHALL be represented as follows.

- The **qualified certificate** supporting the qualified electronic seal of every technical attestation SHALL carry, in its subject field, the name of DGEP in the `organizationName` attribute, the country `RO` in the `countryName` attribute, and the registration identifier of DGEP as stated in the official records in the `organizationIdentifier` attribute, the last built as clause 5.1.4 of [ETSI EN 319 412-1] requires. The registration identifier of DGEP is its fiscal identification code (*cod de identificare fiscală*), `26362870`. RO_DOM_31 governs that certificate, and RO_DOM_16 requires it to be included in every technical attestation.
- The data `issuing_authority`, `issuing_country` and `issuer_registration_identifier` of Section 2.5 SHALL be carried only in that certificate. The claims `issuing_authority`, `issuing_country` and `iss_reg_id` defined in [ETSI TS 119 472-1] SHALL NOT be included in the attestation.

Where the name of DGEP is carried as a value, it SHALL be the exact string `Direcția Generală pentru Evidența Persoanelor`, encoded in UTF-8 with Romanian diacritics, in Romanian only, and SHALL NOT be translated, transliterated or abbreviated. Where the country is carried as a value, it SHALL be the exact string `RO`.

*Transposes requirement ARB_14 in Topic 12 in Annex 2 of the ARF, and requirements PuB-EAA-4.2.4.3-01 to -06 of [ETSI TS 119 472-1]. [ETSI TS 119 472-1] requires a PuB-EAA to carry the issuer's name, country and registration identifier, and lets them be carried either as claims or within the qualified certificate (PuB-EAA-5.2.4.3-01 to -03); requirements EAA-5.2.4.1-03, -07 and -11 forbid the corresponding claims where the certificate is incorporated, which RO_DOM_16 requires. Requirement PSB-8.1-02 of [ETSI TS 119 412-6] applies [ETSI EN 319 412-3] to the certificate of a provider that is a legal person, and requirements LEG-4.2.1-2 to -6 of [ETSI EN 319 412-3] place its country, its full registered name and its identifier in the `countryName`, `organizationName` and `organizationIdentifier` attributes of the subject field.*

**RO_DOM_13** — Every technical attestation SHALL carry an attestation identifier, in the claim `jti`. Its value SHALL be generated by DGEP at random for each technical attestation, SHALL carry at least 128 bits of entropy, SHALL differ between any two technical attestations DGEP issues, and SHALL NOT be derived from any attribute of the User or from the number of any document DGEP issues. The format of the value — its length and character set — is *to be established*.

> **UNDER REVIEW — N2.** The format of the attestation identifier is not settled, and is to be fixed before first issuance. The rest of this provision is in force, including the randomness and uniqueness of the identifier.

*Annex VII, point (f), requires the attestation identity code. Requirement EAA-5.2.3-02 of [ETSI TS 119 472-1] leaves `jti` optional in the [SD-JWT VC] encoding, and this provision makes it mandatory because Annex VII does. A value unique to each technical attestation satisfies requirement ISSU_35 in Topic 10 in Annex 2 of the ARF, which forbids a value shared between attestations from serving as a correlator.*

**RO_DOM_14** — `issuance_date` SHALL be the date on which DGEP issued the logical certificate of domicile. `expiry_date` SHALL be the earliest of:

- (a) four years after `issuance_date`: the day before the day of the fourth following year that bears the same day and month as `issuance_date`, or, where that year has no such day, 28 February of that year;
- (b) the date of expiry of the User's identity document, as recorded in RNEP;
- (c) the date of expiry of the administrative validity period of the PID presented at issuance under RO_DOM_23 (Chapter 4, under review).

DGEP SHALL NOT issue the attestation where the date in (b) or (c) is earlier than `issuance_date`.

> **UNDER REVIEW — N1.** The administrative validity period stated in this provision is the position of this Rulebook as drafted, and may change.

**RO_DOM_15** — The relationship between the administrative validity period and the technical validity period of a technical attestation SHALL be as follows.

- The administrative validity period of a logical certificate of domicile begins at 00:00:00 on `issuance_date` and ends at 23:59:59 on `expiry_date`, both in the local time of Romania. `adm_nbf` and `adm_exp` express those two instants.
- A Relying Party determining whether an attestation is within its administrative validity period SHALL apply the convention in the preceding bullet, and SHALL NOT evaluate `issuance_date` and `expiry_date` against its own local date.
- A technical attestation SHALL NOT carry an `nbf` earlier than the beginning, nor an `exp` later than the end, of that administrative validity period.
- Every instant carried in `iat`, `nbf` and `exp` SHALL be a whole hour, its minutes and seconds being zero. `nbf` SHALL be the beginning of the hour in which the technical attestation is issued, `iat` SHALL carry the same instant as `nbf`, and `exp` SHALL be the latest whole hour that does not fall after the end of the technical validity period of the technical attestation.
- DGEP SHALL cease supplying technical attestations of a logical certificate of domicile when its administrative validity period ends or when it is revoked.

> **UNDER REVIEW — N13.** The rounding of `iat`, `nbf` and `exp` to the whole hour stated in this provision is the position of this Rulebook as drafted, and may change. The rest of the provision is not affected.

*The technical validity period is carried in `nbf` and `exp`, as requirements EAA-5.2.7.1-01 to -04 of [ETSI TS 119 472-1] require. Requirements EAA-5.2.7.2-01 to -06 carry the administrative dates in `adm_nbf` and `adm_exp`, as NumericDates, both or neither. Rounding `iat`, `nbf` and `exp` to the hour serves requirement ISSU_36 in Topic 10 in Annex 2 of the ARF, which forbids timestamps that allow technical attestations to be identified as members of the same batch.*

**RO_DOM_16** — Every technical attestation SHALL carry, in the protected header of its signature, the URL from which the qualified certificate supporting its qualified electronic seal can be downloaded free of charge, the SHA-256 digest of that certificate, and the certificate itself with its chain up to, but not including, the trust anchor:

| | Header parameter |
|---|---|
| URL | `x5u` |
| Digest | `x5t#S256` |
| Certificate and chain | `x5c` |

The URL is *to be established*. DGEP SHALL keep the certificate downloadable from it, free of charge and without authentication, for at least as long as any technical attestation sealed with the corresponding key remains within its technical validity period.

> **UNDER REVIEW — N3.** The URL is not settled. It is embedded in every technical attestation and is to be fixed before first issuance. The rest of this provision is in force.

*Transposes requirement ARB_20 in Topic 12 in Annex 2 of the ARF and requirements PuB-EAA-4.2.4.3-07, PuB-EAA-4.6.3-02 and PuB-EAA-5.6.3-02 and -03 of [ETSI TS 119 472-1], and PuB-EAA-4.6.3-03 as adapted by Annex II of [CIR 2024/2979]. Those requirements make the certificate and its chain a recommendation; this provision makes them mandatory. The location is carried as metadata of the signature and not as an attribute: [ETSI TS 119 472-1] defines no attribute for it.*

### 2.6 Optional metadata

**RO_DOM_17** — *To be established — under analysis.*

> **UNDER REVIEW — N4.** This section is not settled, and its content is withdrawn pending decision.

### 2.7 Conditional metadata

The attestation has no conditional metadata.

---

## 3 Attestation encoding

*Requirement ARB_02 in Topic 12 in Annex 2 of the ARF obliges the Scheme Provider to analyse whether a User must be able to present the attestation in proximity to the Relying Party without using the internet, and, if so, to require the [ISO/IEC 18013-5] format. That analysis has been carried out. Proof of domicile is asked for by public authorities and by service providers as a step in a procedure they conduct online. It is not necessary for the attestation to be presented without using the internet, and the [ISO/IEC 18013-5] format is accordingly not required. RO_DOM_03 requires the [SD-JWT VC] format alone.*

A [W3C VCDM v2.0] encoding is not specified. Requirement ARB_01 in Topic 12 in Annex 2 of the ARF does not permit one for a PuB-EAA.

### 3.1 ISO/IEC 18013-5-compliant encoding

Not specified. See the opening of Chapter 3.

### 3.2 SD-JWT VC-based encoding

#### 3.2.1 Verifiable Credential Type and profile

**RO_DOM_18** — A [SD-JWT VC]-compliant attestation SHALL use the Verifiable Credential Type `urn:ro:mai:domicile:1`, SHALL carry the claim `vct#integrity` computed over the Type Metadata published under RO_DOM_21, and SHALL comply with the *IETF SD-JWT VC Profile* specified in Section 6.1 of [HAIP]. Where that profile constrains a matter this section leaves open, the profile governs. The type does not extend another type.

*Transposes requirements ARB_01b and ARB_05 in Topic 12 in Annex 2 of the ARF, and requirements EAA-5.2.1.2-01 to -03 of [ETSI TS 119 472-1]. The value is unique within the EUDI Wallet ecosystem by construction, being a URN in the namespace of the Ministry of Internal Affairs.*

A JSON string in the attestation SHALL be encoded in UTF-8 and SHALL support the full Unicode range.

#### 3.2.2 Claims

The claim tables below follow requirement ARB_06b in Topic 12 in Annex 2 of the ARF: every claim name is registered in [IANA-JWT-Claims], or is a Private Name specific to this attestation type.

**Claims registered in [IANA-JWT-Claims]**

| Data Identifier | Claim name | Encoding format | Reference | Inclusion | Disclosable |
|---|---|---|---|---|---|
| family_name | `family_name` | string | Section 5.1 of [OIDC] | SHALL | MUST |
| given_name | `given_name` | string | Section 5.1 of [OIDC] | SHALL | MUST |
| birth_date | `birthdate` | string, [ISO 8601-1] `YYYY-MM-DD` | Section 5.1 of [OIDC] | SHALL | MUST |
| — | `iss` | string, URL | Section 4.1.1 of [RFC 7519] | SHALL | not selectively disclosable under [SD-JWT VC] |
| — | `iat` | NumericDate | Section 4.1.6 of [RFC 7519] | SHALL | MUST |
| attestation_identifier | `jti` | string | Section 4.1.7 of [RFC 7519] | SHALL, per RO_DOM_13 | MUST NOT |
| technical_validity | `nbf`, `exp` | NumericDate | Section 4.1.5 and 4.1.4 of [RFC 7519] | SHALL | not selectively disclosable under [SD-JWT VC] |
| — | `vct`, `vct#integrity` | string | [SD-JWT VC] | SHALL | not selectively disclosable under [SD-JWT VC] |
| status | `status` | object, see RO_DOM_32 | [Token Status List] | SHALL | not selectively disclosable under [SD-JWT VC] |
| — | `cnf` | object, see RO_DOM_25 (Chapter 4, under review) | [RFC 7800] | SHALL | not selectively disclosable under [SD-JWT VC] |

**Private Names specific to this attestation type**

| Data Identifier | Claim name | Encoding format | Notes | Inclusion | Disclosable |
|---|---|---|---|---|---|
| domicile_address | `domicile_address` | JSON object, see RO_DOM_20 | Each member is a nested claim | SHALL | MUST |
| domicile_established_date | `domicile_established_date` | string, [ISO 8601-1] `YYYY-MM-DD` | | SHALL where RO_DOM_09 provides | MUST |
| category | `category` | string | Defined in [ETSI TS 119 472-1] | SHALL | MUST NOT |
| issuance_date | `adm_nbf` | NumericDate, see RO_DOM_15 | Defined in [ETSI TS 119 472-1] | SHALL | MUST |
| expiry_date | `adm_exp` | NumericDate, see RO_DOM_15 | Defined in [ETSI TS 119 472-1] | SHALL | MUST |

`category`, `adm_nbf` and `adm_exp` are defined by [ETSI TS 119 472-1] for every EAA and are registered in no registry. They are used in this type as Private Names, ARB_06b admitting no other category for them.

The claim `iss` SHALL carry the Credential Issuer Identifier of DGEP, as published in its Credential Issuer metadata under [OpenID4VCI]. The claim `iat` SHALL carry the time at which the technical attestation was issued, rounded as RO_DOM_15 requires. Neither identifies the User; `iss` identifies DGEP, as the qualified certificate in `x5c` also does.

*Requirements EAA-5.2.6-01 and -02 of [ETSI TS 119 472-1] let an EAA carry `iat`, with the semantics of the issuance time; this Rulebook makes it mandatory. [ETSI TS 119 472-1] sets no requirement on `iss`. Both are carried so that every technical attestation states its issuer and its time of issuance in the claims as well. `iat` is a timestamp of the technical attestation, and is therefore subject to requirement ISSU_36 in Topic 10 in Annex 2 of the ARF, which forbids timestamps that allow technical attestations to be identified as members of the same batch.*

**Data carried outside the claims**

| Data Identifier | Carried in | Reference |
|---|---|---|
| issuing_authority | The `organizationName` attribute of the subject field of the first certificate in `x5c` | RO_DOM_12 |
| issuing_country | The `countryName` attribute of the subject field of the first certificate in `x5c` | RO_DOM_12 |
| issuer_registration_identifier | The `organizationIdentifier` attribute of the subject field of the first certificate in `x5c` | RO_DOM_12 |
| signing_certificate_location | The header parameters `x5u` and `x5t#S256` | RO_DOM_16 |

The first certificate in `x5c` is the qualified certificate supporting the qualified electronic seal of the attestation (RO_DOM_16). No claim carries the data in this table: the claims `issuing_authority`, `issuing_country` and `iss_reg_id` are not carried (RO_DOM_12), and neither is `sub`.

**RO_DOM_19** — In a [SD-JWT VC]-compliant attestation, DGEP SHALL make selectively disclosable every claim marked **MUST** in the tables above, and every member of `domicile_address`, and SHALL NOT make selectively disclosable any member of `county_locality`. DGEP SHALL NOT make selectively disclosable a claim marked **MUST NOT**, nor any claim that [SD-JWT VC] defines as not selectively disclosable. No claim of the attestation is marked **MAY**.

*Transposes requirement ARB_30 in Topic 12 in Annex 2 of the ARF, and requirement ISSU_36a in Topic 10, which requires the beginning or end of a validity period relevant to the use case to be carried in selectively disclosable attributes; `adm_nbf` and `adm_exp` are those attributes. `iat`, which says when the User obtained the technical attestation, is selectively disclosable because no Relying Party needs it to rely on the attestation. The two claims marked MUST NOT, `category` and `jti`, disclose nothing about the User, and Annex VII requires both to be part of every attestation.*

**RO_DOM_20** — The `domicile_address` claim SHALL be a JSON object whose members are those of RO_DOM_08, under the following names. It SHALL NOT carry any other member.

| Member of RO_DOM_08 | Member name | Encoding | Presence | Disclosable |
|---|---|---|---|---|
| full_address | `full_address` | string | SHALL | MUST |
| country | `country` | string | SHALL | MUST |
| county | `county` | string | SHALL | MUST |
| county_locality | `county_locality` | JSON object, with the members below | SHALL | MUST |
| county_locality.county | `county_locality.county` | string | SHALL | MUST NOT |
| county_locality.sector | `county_locality.sector` | string | SHALL where RO_DOM_08 provides | MUST NOT |
| county_locality.locality | `county_locality.locality` | string | SHALL | MUST NOT |

*The member names are those of RO_DOM_08, so that the encoding and Chapter 2 use the same names. The names `country` and `locality` are also those of the `address` claim of Section 5.1.1 of [OIDC], as requirement ARB_08 in Topic 12 in Annex 2 of the ARF recommends; `county_locality` groups the county with the sector and the locality as the note to requirement ARB_30 provides. The object is a Private Name of this type and not the registered `address` claim, which does not carry `full_address`, `county`, `sector` or `county_locality` and does not denote a domicile.*

#### 3.2.3 Type Metadata

**RO_DOM_21** — DGEP SHALL author and publish Type Metadata for `urn:ro:mai:domicile:1`, as defined in Chapter 6 of [SD-JWT VC]. The Type Metadata SHALL be consistent with this Rulebook; where they diverge, this Rulebook prevails and the Type Metadata is corrected.

The `display` array of that Type Metadata SHALL carry entries for at least Romanian and English, identified by the `lang` member, whose value is a language tag as specified in [BCP 47], covering the attestation type and every claim of Section 3.2.2 and every member of `domicile_address`. The Type Metadata SHALL carry the Claim Selective Disclosure Metadata defined in Section 9.4 of [SD-JWT VC] for every claim, expressing the rule stated in RO_DOM_19.

*Requirement ARB_31 in Topic 12 in Annex 2 of the ARF recommends this; it is mandatory here, because requirement EAA-5.2.1.2-02 of [ETSI TS 119 472-1] requires `vct` to point to Type Metadata.*

**RO_DOM_22** — DGEP SHALL publish this Rulebook in the catalogue of attestation rulebooks, complying with the applicable requirements of Topic 12 in Annex 2 of the ARF. Where DGEP registers an attestation scheme for the certificate of domicile in the catalogue of attestation schemes established under Article 8 of [CIR 2025/1569], that registration SHALL reference this Rulebook, as requirement ARB_33 requires, and SHALL state that attestations within its scope are issued as PuB-EAAs.

*The second sentence transposes requirement ARB_33 in Topic 12 in Annex 2 of the ARF, and gives the statement Article 8(3)(i) of [CIR 2025/1569] requires a request to include a scheme to contain.*

#### 3.2.4 Encoding notes

The protected header of the issuer-signed JWT carries `typ` with the value `dc+sd-jwt`, as [SD-JWT VC] requires, and `alg`, besides the parameters RO_DOM_16 requires.

#### 3.2.5 Example

EXAMPLE: The following shows the payload of a [SD-JWT VC]-compliant attestation before encoding into the SD-JWT format. The User is born on 12 February 1978 and has their domicile in Cluj-Napoca, in a block of flats; the domicile is not in Bucharest, so `county_locality` carries no sector.

> **UNDER REVIEW — N2, N3, N7, N8, N13.** This example illustrates values that are not settled. The values shown for them are illustrative.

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

The issuer-signed payload replaces the eight selectively disclosable top-level claims by their digests, and the members of `domicile_address` by digests inside its disclosure:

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

Its protected header is:

```json
{
  "alg": "ES256",
  "typ": "dc+sd-jwt",
  "x5u": "https://<signing-certificate-url>",
  "x5t#S256": "<SHA-256 of the signing certificate>",
  "x5c": ["<qualified certificate of DGEP>", "<intermediate certificate>"]
}
```

Notes on the example:

- **The disclosures are real.** Each digest in `_sd` is the SHA-256 of a disclosure string, and `RO_DOM_Data_Model.md` lists every disclosure, its salt and its digest, including the four members of `domicile_address`, so that each can be recomputed. The certificate, its digest, `vct#integrity` and the signature are illustrative.
- **`nbf`** and **`exp`** are 1 October 2026 at 09:00:00 UTC and 1 November 2026 at the same time, whole hours as RO_DOM_15 requires; the rounding is not settled (**N13**). The technical validity period is not settled (**N7**), so the interval is illustrative.
- **`iat`** is the time of issuance rounded down to the hour, and so the same instant as `nbf`, as RO_DOM_15 requires. It is selectively disclosable, and the issuer-signed payload carries its digest.
- **`iss`** is the Credential Issuer Identifier of DGEP; the value shown is a placeholder.
- **`adm_nbf`** is 30 September 2026 at 21:00:00 UTC, which is 00:00:00 on 1 October 2026 in the local time of Romania, and **`adm_exp`** is 30 September 2030 at 20:59:59 UTC, which is 23:59:59 on that day in the local time of Romania, as RO_DOM_15 requires. The period between them is four years, as point (a) of RO_DOM_14 provides.
- **`jti`** is random (RO_DOM_13; **N2** for the format).
- **`cnf`** holds the public key of the key pair whose private key is held in the WSCA/WSCD of the Wallet Unit, as RO_DOM_25 (Chapter 4, under review) requires.
- **Every URL in this listing is a placeholder and none is an endpoint** (**N3**, **N8**; the value of `iss` is fixed by the Credential Issuer metadata of DGEP).

### 3.3 W3C Verifiable Credentials Data Model-based encoding

Not specified. See the opening of Chapter 3.

---

## 4 Attestation usage

> **UNDER REVIEW — N7, N11.** This chapter is under review as a whole (N11) and is not part of the current version: only its heading is shown, and it will be added in a next version. N7, a matter within it, also remains open.

---

## 5 Trust anchors

The trust anchors of a PuB-EAA Provider are published by the Commission in the List of Trusted Entities of PuB-EAA Providers, compiled from the notifications made by the Member States.

**RO_DOM_29** — Romania SHALL notify DGEP to the Commission as a public sector body issuing PuB-EAAs, as Article 45f(3) of the European Digital Identity Regulation and Article 5 of [CIR 2025/1569] require, using the common system provided by the Commission and complying with [Technical Specification 2].

**RO_DOM_30** — DGEP SHALL be registered in the Romanian registry established under Topic 27 in Annex 2 of the ARF as a PuB-EAA Provider, and SHALL register one or more Services and, for each, the attestation types it intends to issue, which for every Service issuing the certificate of domicile SHALL include `urn:ro:mai:domicile:1`.

**RO_DOM_31** — Every technical attestation SHALL be sealed by DGEP with a **qualified electronic seal**. The qualified certificate supporting it SHALL comply with clause 8 of [ETSI TS 119 412-6] and SHALL contain the QcType statement defined in [ETSI EN 319 412-5] with the value `id-etsi-qct-eidaspsbeaa`, and SHALL carry the certified attributes required by Article 45f(1)(b) of the European Digital Identity Regulation: that DGEP is established under Romanian law as the body responsible for RNEP, data representing RNEP, and the identification of that law.

The private keys used to seal the attestation SHALL be generated and held in a qualified electronic signature creation device, SHALL NOT be exportable from it in plaintext, and SHALL be subject to a documented lifecycle covering generation, activation, rotation, revocation and destruction. Rotation of a key SHALL NOT invalidate technical attestations already sealed with the superseded key for the remainder of their technical validity period.

DGEP SHALL have a policy governing all aspects of the issuance and management of the attestation, in line with clauses 6 and 7 of [ETSI TS 119 471] as adapted by Annex I of [CIR 2025/1569], complying with at least the extended normalised certificate policy (NCP+) requirements of [ETSI EN 319 411-1] insofar as they are applicable to the issuance of a PuB-EAA.

*Transposes requirements ISSU_72 and ISSU_73 in Topic 10 in Annex 2 of the ARF, and requirements PuB-EAA-4.6.3-01 and PuB-EAA-5.6.3-01 of [ETSI TS 119 472-1] and PuB-EAA-4.6.3-04 as adapted by Annex II of [CIR 2024/2979].*

---

## 6 Revocation

**RO_DOM_32** — The attestation SHALL be revocable. DGEP SHALL use an **Attestation Status List** for its revocation, and the `status` claim SHALL contain a `status_list` member as specified in Section 6.2 of [Token Status List]. The following apply:

- a status SHALL indicate only whether the attestation is revoked or not revoked, and the `bits` element of every status list SHALL be set to 1; no other status, including suspension, SHALL be used;
- a revocation SHALL be permanent, and DGEP SHALL NOT reverse it;
- DGEP SHALL assign the index of each technical attestation at random, and SHALL represent on each Attestation Status List a number of technical attestations sufficient to ensure herd privacy;
- DGEP SHALL NOT require a Relying Party to authenticate itself before retrieving an Attestation Status List;
- DGEP SHALL be the only party able to revoke the attestation.

*Transposes requirement ARB_23 in Topic 12 in Annex 2 of the ARF, and requirements VCR_01b, VCR_03, VCR_04, VCR_11a, VCR_16, VCR_17 and VCR_18 in Topic 7; requirements EAA-4.2.11.1-06 and -06.1 and EAA-5.2.10.1-06 of [ETSI TS 119 472-1] as adapted by Annex II of [CIR 2024/2979]; Article 45f(4) of the European Digital Identity Regulation; and Article 4(2), (4) and (5) of [CIR 2025/1569].*

**RO_DOM_33** — The URL at which Relying Parties and other entities can retrieve the Attestation Status Lists is *to be established*.

> **UNDER REVIEW — N8.** The URL is not settled. It is embedded in every technical attestation and is to be fixed before first issuance. RO_DOM_32 is in force.

*Requirement ARB_24a in Topic 12 in Annex 2 of the ARF requires this Rulebook to specify the URL.*

**RO_DOM_34** — DGEP SHALL revoke every technical attestation of a logical certificate of domicile, without undue delay, where:

- (a) the User asks DGEP to revoke it;
- (b) the security of the attestation, or of the key used to seal it, has been compromised;
- (c) the Wallet Unit to which it was issued has been revoked by its Wallet Provider;
- (d) DGEP issues a new logical certificate of domicile to the same Wallet Unit, under RO_DOM_01;
- (e) Union or Romanian law requires it.

For ground (c), DGEP SHALL, throughout the technical validity period of every technical attestation it has issued, verify **at least once every 24 hours** whether the Wallet Instance Attestation and the Key Attestation presented at its issuance have been revoked, using the status information they carry. Where either has been revoked, ground (c) arises.

A technical attestation with less than 24 hours of its technical validity period remaining at the time ground (c) or (d) arises need not be revoked.

> **UNDER REVIEW — N9.** The grounds of revocation are the position of this Rulebook as drafted and may change; further grounds are under analysis. The rest of Chapter 6 is settled.

*Ground (a) transposes Article 4(3)(a) of [CIR 2025/1569] and requirement VCR_07b in Topic 7 in Annex 2 of the ARF; ground (b) Article 4(3)(b) and requirement VCR_06; ground (c) is the policy requirement WURevocation_19 in Topic 38 requires DGEP to publish, exercising the permission in requirement VCR_07d in Topic 7, and the verification for ground (c) is that of requirement WURevocation_18 in Topic 38, which WURevocation_19 applies to an Attestation Provider; the interval of 24 hours follows LC_GEN-4 in Annex Ib of [CIR 2024/2979], which binds a provider of person identification data, and is a national choice for this attestation; ground (e) Article 4(3)(c).*

**RO_DOM_35** — A change of domicile does not affect the Romanian PID, which carries no address, and does not of itself require the PID to be revoked.

---

## 7 Compliance

This chapter states how this Rulebook complies with Regulation (EU) No 910/2014, as amended by Regulation (EU) 2024/1183, and with the Commission Implementing Regulations adopted under it; on which provisions of Romanian law the attestation rests; and, second to those, how it relates to the ARF and to the template for Attestation Rulebooks.

**The Regulation and its Implementing Regulations bind; the ARF does not.** The ARF, including the high-level requirements in Annex 2 and the [Rulebook template], has no legal force of its own. A requirement of the ARF binds a party to the attestation only where an Implementing Regulation imposes it, or where a provision of this Rulebook adopts it, in which case it binds because, and to the extent that, this Rulebook does. Section 1.1 provides that, where this Rulebook is inconsistent with the European Digital Identity Regulation, with the Implementing Regulations it names or with Romanian law, those instruments prevail.

### 7.1 The Regulation and its Implementing Regulations

This Rulebook gives effect to the European Digital Identity Regulation and its Implementing Regulations where they bear on the attestation, and each provision that does so names the Article, in its text or in its note. A provision of those acts binds a party to the attestation whether or not this Rulebook restates it.

**Every technical attestation is issued with a validity period of more than 24 hours** (RO_DOM_26, Chapter 4, under review), so Article 4(3) of [CIR 2025/1569] applies to every one of them.

### 7.2 Romanian law

The attestation states the domicile of a Romanian citizen as RNEP records it under Romanian law. Section 1.5.1 lists the Romanian instruments on which it rests, and the provisions that rely on them cite them where they do.

**The law under which DGEP is responsible for RNEP.** Article 45f(1)(b) of the European Digital Identity Regulation requires that law to be identified in the qualified certificate supporting the seal, and Annex III, point (1), of [CIR 2025/1569] requires it to be notified. RO_DOM_31 and RO_DOM_29 give effect to those requirements.

### 7.3 The ARF and the template for Attestation Rulebooks

This Rulebook is drafted to comply with all applicable requirements in Topic 12 (Attestation Rulebooks) in Annex 2 of the ARF, and to follow the template for Attestation Rulebooks, as ARB_29 recommends. Where a provision of this Rulebook transposes a requirement of the ARF, it says so in its note.

**What has been assessed.** Conformance with Annex VII of the European Digital Identity Regulation has been assessed point by point, conformance with Topic 12 requirement by requirement, and conformance with the template section by section. Those requirements of Annex 2 outside Topic 12 that bear on a PuB-EAA Provider have been assessed against the same revision, and those that the provisions of this Rulebook transpose are cited where they are transposed. The record of the assessment is kept outside this Rulebook.

**What is not yet settled.** The markings described in Section 1.3 identify it.

**Where the ARF and a binding instrument disagree, this Rulebook follows the binding one.** Requirement ARB_25 requires the attribute `attestation_legal_category`, as specified in the template. Version 1.5 of the template renamed that attribute `category`, with the value `urn:etsi:esi:eaa:eu:pub`, following [ETSI TS 119 472-1], which Annex II of [CIR 2024/2979] makes binding on every PuB-EAA. This Rulebook carries `category`, and ARB_25 is satisfied on that basis.

**The location of the certificate.** Requirement ARB_20 requires the location of Annex VII, point (h), to indicate at least the URL of a machine-readable trust anchor. Annex VII, point (h), itself, version 1.5 of the template for a PuB-EAA, and [ETSI TS 119 472-1] all describe that location as the place where the qualified certificate supporting the seal can be downloaded. RO_DOM_16 carries that URL, with the digest of the certificate and its chain, and a Relying Party obtains the trust anchor itself from the List of Trusted Entities of PuB-EAA Providers under Chapter 5. ARB_20 is satisfied on that basis.

---

## 8 References

| Reference | Document |
|---|---|
| **[Reg. eIDAS 2]** | Regulation (EU) No 910/2014 of the European Parliament and of the Council, as amended by Regulation (EU) 2024/1183 as regards establishing the European Digital Identity Framework. |
| **[CIR 2024/2977]** | Commission Implementing Regulation (EU) 2024/2977 laying down rules for the application of Regulation (EU) No 910/2014 of the European Parliament and of the Council as regards person identification data and electronic attestations of attributes issued to European Digital Identity Wallets, as amended by [CIR 2026/1731]. |
| **[CIR 2024/2979]** | Commission Implementing Regulation (EU) 2024/2979 laying down rules for the application of Regulation (EU) No 910/2014 of the European Parliament and of the Council as regards the integrity and core functionalities of European Digital Identity Wallets, as amended by [CIR 2026/1731]. |
| **[CIR 2024/2982]** | Commission Implementing Regulation (EU) 2024/2982 laying down rules for the application of Regulation (EU) No 910/2014 of the European Parliament and of the Council as regards protocols and interfaces to be supported by the European Digital Identity Framework, as amended by [CIR 2026/1731]. |
| **[CIR 2025/1569]** | Commission Implementing Regulation (EU) 2025/1569 laying down rules for the application of Regulation (EU) No 910/2014 of the European Parliament and of the Council as regards qualified electronic attestations of attributes and electronic attestations of attributes provided by or on behalf of a public sector body responsible for an authentic source, as amended by [CIR 2026/1735]. |
| **[CIR 2026/1731]** | Commission Implementing Regulation (EU) 2026/1731 of 15 July 2026, amending Implementing Regulations (EU) 2024/2977, 2024/2979, 2024/2980 and 2024/2982. Its Annex IV replaces Annex II of [CIR 2024/2979]. |
| **[CIR 2026/1735]** | Commission Implementing Regulation (EU) 2026/1735 of 15 July 2026, amending [CIR 2025/1569]. |
| **[OUG 97/2005]** | *Ordonanța de urgență a Guvernului* no. 97/2005 on the records, domicile, residence and identity documents of Romanian citizens, republished as amended. |
| **[Civil Code]** | *Codul civil*, Law no. 287/2009, republished as amended. |
| **[HG 295/2021]** | *Hotărârea Guvernului* no. 295/2021, approving the methodological norms for the application of [OUG 97/2005], as amended. |
| **[HG 220/2006]** | *Hotărârea Guvernului* no. 220/2006, approving the working norms on obtaining and transmitting abroad civil status certificates and extracts and data on the domicile and residence of persons, as amended. |
| **[ARF]** | European Digital Identity Wallet — Architecture and Reference Framework, release 3.0.0. |
| **[Rulebook template]** | The template for Attestation Rulebooks, version 1.5, 8 July 2026. Requirement ARB_29 in Topic 12 in Annex 2 of the ARF recommends following its structure and contents. |
| **[ETSI TS 119 472-1]** | ETSI TS 119 472-1 V1.2.1 (2026-02), Electronic Signatures and Trust Infrastructures (ESI); Profiles for Electronic Attestation of Attributes; Part 1: General requirements. Clauses 2 to 6 apply, with adaptations, under Annex II of [CIR 2024/2979]. |
| **[ETSI TS 119 412-6]** | ETSI TS 119 412-6 V1.1.1 (2025-09), Certificate profile requirements for PID, Wallet, EAA, QEAA, and PSBEAA providers. |
| **[ETSI EN 319 412-1]** | ETSI EN 319 412-1 V1.6.1 (2025-06), Certificate Profiles; Part 1: Overview and common data structures. Clause 5.1.4 builds the registration identifier. |
| **[ETSI EN 319 412-3]** | ETSI EN 319 412-3 V1.3.1 (2023-09), Certificate Profiles; Part 3: Certificate profile for certificates issued to legal persons. Clause 4.2.1 specifies the subject field. |
| **[ETSI EN 319 412-5]** | ETSI EN 319 412-5 V2.5.1, Certificate Profiles; Part 5: QCStatements. |
| **[ETSI EN 319 411-1]** | ETSI EN 319 411-1, Policy and security requirements for Trust Service Providers issuing certificates; Part 1: General requirements. Requirement ISSU_72 requires the issuance policy of a PuB-EAA Provider to comply with at least its NCP+ requirements. |
| **[ETSI TS 119 471]** | ETSI TS 119 471 V1.1.1 (2025-05), Policy and security requirements for Providers of Electronic Attestation of Attributes Services. Applies, with adaptations, under Article 3(1) and Annex I of [CIR 2025/1569]. |
| **[ISO/IEC 18013-5]** | ISO/IEC 18013-5:2021, Personal identification — ISO-compliant driving licence — Part 5: Mobile driving licence (mDL) application. |
| **[SD-JWT VC]** | SD-JWT-based Verifiable Credentials (SD-JWT VC), draft-ietf-oauth-sd-jwt-vc-13, 6 November 2025, the version to which [ETSI TS 119 472-1] refers. |
| **[Token Status List]** | Token Status List, draft-ietf-oauth-status-list-20, 20 April 2026, as referenced by Annex II of [CIR 2024/2979]. |
| **[OpenID4VCI]** | OpenID for Verifiable Credential Issuance 1.0, 16 September 2025. |
| **[OpenID4VP]** | OpenID for Verifiable Presentations 1.0, 9 July 2025. |
| **[HAIP]** | OpenID4VC High Assurance Interoperability Profile 1.0, 24 December 2025. Section 6.1 specifies the IETF SD-JWT VC Profile. |
| **[OIDC]** | OpenID Connect Core 1.0. |
| **[IANA-JWT-Claims]** | IANA JSON Web Token Claims Registry. |
| **[W3C VCDM v2.0]** | W3C Verifiable Credentials Data Model v2.0. Not specified by this Rulebook. |
| **[Technical Specification 2]** | European Commission Technical Specification 2 — Notification and publication of provider information, referenced by Topic 31 in Annex 2 of the ARF. |
| **[BCP 47]** | Tags for Identifying Languages (RFC 5646 and RFC 4647). |
| **[RFC 2119]** | Key words for use in RFCs to Indicate Requirement Levels. |
| **[RFC 7519]** | JSON Web Token (JWT). |
| **[RFC 7800]** | Proof-of-Possession Key Semantics for JSON Web Tokens (JWTs). |
| **[ISO 3166-1]** | Codes for the representation of names of countries and their subdivisions — Part 1: Country codes. |
| **[ISO 8601-1]** | Date and time — Representations for information interchange — Part 1: Basic rules. |
