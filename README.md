# Romanian Certificate of Domicile Rulebook

The national Attestation Rulebook for the **electronic certificate of domicile** issued in Romania: how an attestation of a Romanian citizen's domicile, as recorded in the National Register of Persons (RNEP), is composed, encoded, issued, presented and revoked within the European Digital Identity Wallet ecosystem. The attestation is an **electronic attestation of attributes issued by a public sector body responsible for an authentic source (PuB-EAA)**, under Article 45f and Annex VII of the European Digital Identity Regulation, in the SD-JWT VC format (`urn:ro:mai:domicile:1`).

Authored and maintained by the Ministry of Internal Affairs, Direcția Generală pentru Evidența Persoanelor (**DGEP**), the PuB-EAA Provider and Attestation Scheme Provider. The Wallet Provider is the Ministry of Internal Affairs, Direcția Generală pentru Comunicații și Tehnologia Informației (**DGCTI**).

## Status

**Version 0.1 - Phase 1 Draft, 12 December 2026.** Five things to know before reading further:

- **Scope.** This version governs the issuance of the attestation to **Romanian citizens whose domicile is in Romania**. It attests the domicile only; a residence is attested separately.
- **Chapter 4 is not part of this version.** Chapter 4 — attestation usage: issuance, device binding, technical attestations and presentation — is under review; only its heading is shown, and it and its provisions RO_DOM_23 to RO_DOM_28 will be added in a next version. Where the published text refers to them, the reference is marked as under review. Every other chapter is published in full.
- **Section 2.6 carries no content**, and its provision identifier, RO_DOM_17, is reserved. Of the 29 provision identifiers in this version, the other 28 are in force.
- **Provision identifiers are not stable between draft versions.** While the Rulebook is a draft the numbering closes up whenever a provision is removed, so a citation should name the version it was taken from. From the first published version onwards an identifier will be retired rather than reassigned.
- Text marked **`UNDER REVIEW`** is unsettled. Where such a passage reads *"To be established - under analysis"*, nothing is required by it and it cannot be implemented against. Section 1.3 of the Rulebook explains the markings.

## The documents

| File | | |
|---|---|---|
| **`RO_DOM.md`** | **Normative** | **The Rulebook.** Where anything else differs from it, it governs |
| `RO_DOM_Data_Model.md` | Not normative | The data model for implementers — the attributes and claims of Chapters 2 and 3 in one place, with a worked example of a complete attestation |
| `Rationale.md` | Not normative | Why each national decision in the published chapters was taken, and what the alternatives would have cost |

Where a provision of this Rulebook is inconsistent with the European Digital Identity Regulation, its Implementing Regulations or Romanian law, those instruments prevail. Where either companion differs from `RO_DOM.md`, the Rulebook prevails and the companion is to be corrected.

## EU baseline

This Rulebook follows version **1.5** of the template for Attestation Rulebooks, dated 8 July 2026. It was assessed against the revision of Annex 2 of the ARF published with ARF release **3.0.0** of 23 July 2026, and against Annex VII of the European Digital Identity Regulation. The attestation format rests on ETSI TS 119 472-1 **V1.2.1** (2026-02), which Annex II of Implementing Regulation (EU) 2024/2979 makes applicable.

## Feedback

feedback.dgeprulebook@mai.gov.ro
