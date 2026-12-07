# Rationale for the Romanian Certificate of Domicile Rulebook

**Companion to `RO_DOM.md`, the Romanian Certificate of Domicile Rulebook. Accompanies version 0.1 of that document.**

**Author:** Ministerul Afacerilor Interne, Direcția Generală pentru Evidența Persoanelor<br>
**Version:** 0.1 — 12 December 2026<br>
**Feedback:** feedback.dgeprulebook@mai.gov.ro<br>
**References:** the bracketed citations used here are those of the Rulebook; Chapter 8 of `RO_DOM.md` is the reference list for all of them.<br>
**Status:** **Not normative.** It states why the national decisions in `RO_DOM.md` were taken and creates no obligation of its own. `RO_DOM.md` governs; where this document and the Rulebook differ, the Rulebook prevails and this document is to be corrected.

---

## What this document is

This document holds the reasoning behind the national decisions taken in `RO_DOM.md` — why an attribute is carried or declined, why a structure or a value was chosen, and what the alternatives would have cost. It was separated out so that the Rulebook itself carries the rule and the minimum needed to verify it, and a reader looking for a requirement is not reading an argument.

Nothing here creates, varies or qualifies an obligation. Where this document and `RO_DOM.md` appear to differ, `RO_DOM.md` governs and this document is wrong.

**The Rulebook retains**, and this document does not duplicate: the statement of which requirement of the ARF, of an Implementing Regulation or of [ETSI TS 119 472-1] each provision transposes, on which the conformance claimed in its Chapter 7 rests; and any note carrying a normative keyword.

**Related documents.** `RO_DOM_Data_Model.md` states the data model for implementers. The record of conformance against Annex VII, Topic 12 and the template is kept outside the Rulebook, as its Chapter 7 states.

**Part of the Rulebook is under review**, and a reason given here for a provision so marked is the reason for the position as drafted, not for a decision that has been taken. **The UNDER REVIEW markings in `RO_DOM.md` say what is open**; this document notes the number of the marking where a provision is affected. Chapter 4 of the Rulebook is not part of the current version; the entries for its provisions, RO_DOM_23 to RO_DOM_28, will be added with it. Where an entry below cites that chapter or one of its provisions, the citation is marked as under review, and describes the provision as it is drafted. Where a value is withdrawn, this document sets out what the choice turns on, and does not anticipate it.

**This document follows the Rulebook.** There is a heading below for every provision the Rulebook states, in the order it reads, including RO_DOM_17, whose content is withdrawn. Each heading quotes the opening of the provision's text, shortened where it is long; the provision itself, in `RO_DOM.md`, is the only statement of the rule.

**"This Rulebook" below means `RO_DOM.md`.** This document is not a Rulebook and states no requirement of its own.

---

## Why a separate attestation, and why a PuB-EAA

*Why not the PID.* The Romanian PID carries no address. An address changes without any change in the identity the PID attests, and it would go stale within the administrative validity period of a PID; a Relying Party that needs a domicile is better served by an attestation issued for that purpose and obtained again when the domicile changes. This attestation is that one.

*Why now.* The electronic identity card no longer prints the domicile: under Article 17(5^3) of [OUG 97/2005] it is held only on the chip. Article 91 of the [Civil Code] makes the entries in the identity card the proof of domicile, and a card that shows none leaves the holder to prove their domicile by other means — in practice, by the paper certificate. An attestation in the Wallet Unit serves the same purpose and can be presented in the same way as the PID.

*Why a PuB-EAA, and not a QEAA or a non-qualified EAA.* DGEP administers RNEP, the authentic source of the domicile. Article 3, point (46), of the European Digital Identity Regulation defines the PuB-EAA as precisely an attestation issued by the public sector body responsible for an authentic source. Under Article 45b(2) a PuB-EAA has the same legal effect as a lawfully issued attestation in paper form, and under Article 45b(3) it is recognised as a PuB-EAA in every Member State — which is what the paper certificate, issued under Article 29(3) of [OUG 97/2005] for use abroad, exists to achieve. A QEAA would require a qualified trust service provider standing between DGEP and its own register; a non-qualified EAA would carry no such legal effect.

---

## RO_DOM_01 — DGEP SHALL be the sole provider of the attestation described by this Rulebook.

*Why a single provider.* The attestation states what RNEP records, and DGEP is the only body that administers RNEP. A second provider would be attesting a register it does not hold.

*Why one valid logical certificate per Wallet Unit.* A User may ask for a new certificate of domicile at any time — after a move, or simply to replace one. Without the rule, a Wallet Unit could hold two valid certificates of domicile with different addresses, and a Relying Party would receive whichever the Wallet Unit offered. Revoking the earlier one when the later is issued keeps exactly one current statement of the domicile in each Wallet Unit, and costs nothing: the earlier one either carries the same values or carries values that are no longer true. It is also how a certificate stating a superseded domicile is retired: the User's request for a new one revokes it.

---

## RO_DOM_02 — The attestation SHALL be issued by DGEP as a PuB-EAA, in its capacity as the public sector body responsible…

*Why say so in a provision.* Topic 12 in Annex 2 of the ARF branches on the kind of attestation: a different set of requirements binds a Rulebook describing a PuB-EAA from one describing a QEAA or a non-qualified EAA. Stating the kind in a provision, and not only in an introduction, makes the branch against which the Rulebook is assessed traceable to a rule.

*Why name [ETSI TS 119 472-1].* Annex II of [CIR 2024/2979], as replaced by [CIR 2026/1731], makes clauses 2 to 6 of that specification binding on every PuB-EAA issued to a Wallet Unit. Most of the structure of Chapters 2 and 3 — `category`, `adm_nbf` and `adm_exp`, the placement of the certificate in the signature header — follows from it, and the Rulebook says so once, here, rather than leaving a reader to wonder why the attestation does not look like the PID.

---

## RO_DOM_03 — DGEP SHALL offer every logical certificate of domicile in the format specified in [SD-JWT VC], and SHALL NOT…

*Why one format.* The domicile is asked for by public services and by service providers in Romania and in other Member States, as a step in a procedure the Relying Party conducts online. [SD-JWT VC], presented through [OpenID4VP], serves that. The [ISO/IEC 18013-5] format would add only presentation without the internet, which the analysis under ARB_02 found is not needed, at the cost of a second encoding for DGEP to issue, seal, revoke and maintain, and for every Relying Party to be able to verify. The analysis is recorded in the opening of Chapter 3 of the Rulebook because ARB_02 requires it to be.

---

## RO_DOM_04 — RNEP SHALL be the sole source of every attribute value of the attestation.

*Why RNEP and not the PID.* The PID is itself populated from RNEP, so its names and date of birth will ordinarily agree with the record. But a PID is valid for years, and a record can change in the meantime — a change of name, a civil-status rectification. Taking the subject attributes from the PID would let a stale PID put stale data into a fresh attestation. Using the PID only to identify the record, and the record to supply every value, means the attestation is always as current as the register at the moment of issuance.

*Why not the CEI.* The domicile on the chip of a CEI is rewritten when the domicile changes, but the rewriting depends on the holder attending, and the chip can lag behind RNEP. RNEP is the register the law makes authoritative; the chip is a copy of part of it.

---

## RO_DOM_05 — DGEP SHALL issue the attestation only to a Romanian citizen whose record in RNEP carries, at the moment of…

*Why not where the validity has ended.* Where a records officer finds that a person no longer lives at their declared domicile, RNEP records that its validity has ended and the address becomes historical data. An attestation of it would state as current an address the register itself treats as past.

---

## RO_DOM_06 — A string value in the attestation that is taken from RNEP SHALL be carried exactly as recorded there, encoded…

*Why exactly.* A value the issuer has altered is a value the issuer has made up. Upper case, hyphens and Romanian diacritics are how RNEP records names, and the attestation reproduces them as the PID does, so that the two can be compared by a Relying Party that receives both. The same reasoning reaches the address: the county, the sector, the locality and the address in `full_address` are carried as RNEP holds them, and a block called `C4` or a floor called `P` appears in the full address as recorded, not normalised.

*Why both forms of Ș and Ț are carried as they stand.* RNEP holds values written with the comma below and values written with the cedilla. Converting one form to the other would be a substitution by the issuer: the attestation would then differ from the register, and from the PID and any other document produced from the same record, and a Relying Party comparing them would meet a difference the issuer had introduced. How the two forms are compared is a matter for the documented rule of the Relying Party that compares them, and not for the value.

*Why the Relying Party is told not to refuse on case or diacritics.* A Relying Party matching against its own records will meet the same name written differently — without diacritics, in mixed case, transliterated by a foreign system. Refusing the attestation on that ground punishes the User for the Relying Party's records.

---

## RO_DOM_07 — `birth_date` SHALL be taken from the date of birth of record in RNEP.

*Why not from the CNP.* The CNP encodes a date of birth, but a civil-status rectification corrects the date in RNEP without changing the CNP. The attestation does not carry the CNP at all, and the date of birth is taken from where it is authoritatively held: RNEP holds it as a field of its own.

*Why no provision for a partial date.* Some registers hold dates of birth of which the day or the month is unknown, and attestations drawn from them need a convention for the missing part. RNEP records every date of birth in full, so `birth_date` is always a complete date and the Rulebook needs no such convention.

---

## RO_DOM_08 — `domicile_address` SHALL be taken from the domicile of record in RNEP, and SHALL carry the following members, and no other.

*Why the whole address as one string, as RNEP holds it, with the country.* Most Relying Parties need to read the address, store it or print it, and for them a single string is what is wanted. RNEP holds the address in a formatted form, and the attestation carries that form as it stands, so that it states the address exactly as the register does. The only addition is the name of the country at the start: RNEP holds addresses in Romania only and so records no country, but a Relying Party in another Member State reads the string on its own, and without the country it would not be a complete address.

*Why `full_address` and not `formatted`.* The name of a member is read by people as well as by software: by Relying Parties' staff, and by Users looking at what a request asks for. `formatted`, the [OIDC] name, describes how the value is written, not what it is; `full_address` says what it is.

*Why the county, the sector and the locality as well, and nothing finer.* Other Relying Parties need a part of the address: the county, to establish territorial competence; the locality or the sector, to establish eligibility for a local service. These members let the User disclose that part without the rest. Below the locality, the street, the number, the block and the apartment identify a dwelling, and a Relying Party that needs any of them needs the address, which `full_address` carries. Separate members for them would serve no disclosure the User does not already make by presenting the whole address.

*Why the locality and the sector are carried together with the county.* A locality name does not identify a place on its own: the same name recurs in several counties. A sector means something only within the Municipality of Bucharest. Grouping them with the county in one member, presented as a whole, keeps every partial disclosure unambiguous, and leaves three levels at which the address can be presented: the county alone; the county with the locality and, in Bucharest, the sector; and the whole address.

*Why a group, rather than a rule on presentation.* The note to requirement ARB_30 of the ARF says how claims that must not be disclosed without one another are to be handled: as members of one object, selectively disclosable as a whole. The group makes the dependency part of the attestation, so that it holds in every Wallet Unit and for every Relying Party without depending on how either behaves. A rule addressed to Wallet Units could bind only those of one Wallet Solution, and could not be signalled in the attestation itself. The county is carried in `county` as well, because a Relying Party that needs only the county should not receive the locality.

*Why every member but the country is taken as recorded.* A value the Rulebook composed — a county written out from a code, a locality assembled on a template — would be the Rulebook's statement, not the register's, and would need its own rules for every case the register can hold. Taking the members as RNEP holds them keeps RO_DOM_04 true of the address as of every other attribute. The country is the exception: it is the same for every domicile the attestation can attest.

*Why Bucharest is treated separately.* The Municipality of Bucharest is not a county and is not within one; it is divided into six sectors, which perform much of the function of a locality for administrative purposes. Carrying the Municipality in place of the county, and the sector with the locality, keeps the members meaningful for every address in the country, and lets a Relying Party in Bucharest establish the sector — which is often what determines competence there — without the street.

*Why no postal code.* RNEP does not hold one; the list of domicile data in Article 10(3)(c) of the norms approved by [HG 295/2021] contains none. Deriving one from a postal database would introduce a second source and a second set of errors, contrary to RO_DOM_04. The multilingual standard form for domicile under Regulation (EU) 2016/1191 has a field for a postal code; that form is a translation aid, and its fields are not obligations on the attestation.

---

## RO_DOM_09 — `domicile_established_date` SHALL be the date of establishment of the domicile (data stabilirii domiciliului)…

*Why carry it.* RNEP records the date on which the domicile was established, and the paper certificate states it. A number of rights and duties depend on how long a person has had their domicile somewhere — eligibility for local benefits, competence of a court or an authority, residence requirements in other Member States. A Relying Party that needs the duration needs this date, and should not have to ask for the whole address to get it.

*Why conditional.* Older records do not always carry the date. Where RNEP does not record it, the attestation cannot state it, and the condition is determined by the record rather than by DGEP.

---

## RO_DOM_10 — The following data SHALL NOT be included in the attestation…

*The parents' first names and the place of birth.* RNEP holds both. The attestation identifies its holder by name and date of birth, is device-bound, and is presented alongside a PID where identification matters. Neither datum is needed to attest the domicile, and every attribute not received is one a Relying Party cannot demand, retain or lose.

*The identity document.* The specification of the data provided by RNEP lists the type, series and number of the User's identity document. They are not needed to attest the domicile, and carrying them would make every presentation of the domicile a presentation of the number of the identity document.

*The CNP.* The CNP is a persistent identifier, and a speaking one: it discloses sex, date of birth and county of registration. A Relying Party that needs it can obtain it from the PID, under the rules that govern requesting it there. Carrying it here would make every presentation of the domicile linkable to every other presentation of the User. Leaving it out costs nothing in identification: the attestation is issued only to a User who presents the Romanian PID, and a Relying Party that must establish who the User is requests the PID in the same presentation, as RO_DOM_27 (Chapter 4, under review) recommends.

*On the identification of the User.* Names and a date of birth are not guaranteed to be unique, and Annex VII, point (c), asks for data unambiguously representing the subject. The reading taken here rests on requirement PuB-EAA-4.2.6.8-01 of [ETSI TS 119 472-1], which a subject identifier formed from these attributes satisfies, and on note 2 to clause 4.2.6.2 of [ETSI TS 119 472-1]. A stricter reading would require the CNP, with the linkability described above.

*The parts of the address below the locality.* The street, number, block, entrance, floor and apartment are carried within `full_address` and not on their own; the reasons are under RO_DOM_08.

*Residence.* A residence is a different fact, with its own lifecycle: it is registered for a period of at most one year under Article 31(2) of [OUG 97/2005], it lapses at the end of that period, and a new registration is needed to continue it. Mixing it into the attestation of domicile would give one attestation two validity rules and two sets of revocation grounds. It is out of scope of this Rulebook.

---

## RO_DOM_11 — `category` SHALL contain the exact string `urn:etsi:esi:eaa:eu:pub`.

*Why this value and this name.* Annex VII, point (a), requires the indication, and [ETSI TS 119 472-1] — binding through Annex II of [CIR 2024/2979] — expresses it as `category` with this value. The template for Attestation Rulebooks adopted the same name and value in version 1.5. Requirement ARB_25 in Topic 12 still names the attribute `attestation_legal_category`; it was written before the template changed, and points to the template for the attribute it means. The Rulebook follows the instrument that binds and the template that ARB_25 itself refers to.

---

## RO_DOM_12 — The issuing body SHALL be represented as follows.

*Why the issuer is not a claim.* [ETSI TS 119 472-1] lets a PuB-EAA carry the issuer's name, country and registration identifier either as claims or within the qualified certificate supporting its signature, and forbids the claims where the certificate is incorporated. The certificate is incorporated: the [HAIP] profile resolves the issuer key through `x5c`, and RO_DOM_16 requires it. The claims therefore cannot be carried, and the certificate — which the qualified certificate profile already requires to carry those three data — represents the issuer.

*The registration identifier.* DGEP is identified in the official records by its fiscal identification code. The qualified certificate carries that code in the `organizationIdentifier` attribute, in the form [ETSI EN 319 412-1] prescribes, so that a Relying Party can find the issuing body in the public records without relying on its name.

*Why Romanian only.* The name of the authority is its name. A translated form is available from the Type Metadata and from the List of Trusted Entities of PuB-EAA Providers, both of which accommodate more than one language.

---

## RO_DOM_13 — Every technical attestation SHALL carry an attestation identifier…

*Why per technical attestation.* Annex VII, point (f), requires an attestation identity code unique for the issuing body. A code shared by all the technical attestations of a logical certificate would be presented every time any of them was, and would let any two Relying Parties establish that they had seen the same User — exactly what requirement ISSU_35 forbids of a unique element. A random code drawn afresh for every technical attestation is unique for DGEP, which is what Annex VII asks, and correlates nothing.

*Why not the number of another document.* The certificate attesting domicile that DGEP issues under Article 29(3) of [OUG 97/2005] is numbered in a series DGEP assigns. Reusing that numbering would make the electronic attestation's identifier predictable and sequential, and would suggest a link between two documents that are issued independently.

*On the format, under review.* What remains open under **N2** is the length and character set of the value, which bear on interoperability with Relying Parties' systems and on whether DGEP needs to retain the identifier for audit. The randomness and uniqueness rules do not depend on that choice.

---

## RO_DOM_14 — `issuance_date` SHALL be the date on which DGEP issued the logical certificate of domicile.

*Why an attestation of something that does not expire needs an expiry date.* The domicile itself has no term: it lasts until the person establishes another, or until its validity is found to have ended. The attestation is different. It is a statement of what RNEP recorded when it was issued. An administrative validity period limits how long that statement can be relied on without being obtained again, and gives every Relying Party a bound on how old the statement can be.

*Why four years.* A short period gives a Relying Party a fresher statement but requires the User to obtain the attestation again more often, although the domicile itself has no term. A long period spares the User that, but lets a statement of a superseded domicile remain valid for longer unless something other than the period ends it. Four years is chosen as a balance between the two. Nothing in this Rulebook ends an attestation because the record in RNEP has changed: a statement of a superseded domicile ceases to be valid when its period ends, when the User obtains a new certificate in the same Wallet Unit, which revokes the earlier one (RO_DOM_01), or on another ground of RO_DOM_34. Further grounds of revocation are under analysis under **N9**.

*Why the identity document and the PID limit it.* The paper certificate is valid for no longer than the holder's identity document, and the attestation follows it. The identity document is the instrument on which the domicile is entered under [OUG 97/2005]; when it expires, the User renews it and the record is checked again. The attestation is issued on the strength of the PID presented under RO_DOM_23 (Chapter 4, under review); an attestation outliving that PID would outlive the verification of identity it was issued on. Neither document is carried by the attestation; their dates only bound its validity.

*Why the dates have day precision.* [ETSI TS 119 472-1] carries the administrative period as two instants, `adm_nbf` and `adm_exp`. Fixing them at the beginning and the end of the day in Romania keeps them to the dates `issuance_date` and `expiry_date` that Chapter 2 defines, and avoids an issuance instant to the second, which would add a timestamp common to all the technical attestations of a logical certificate.

---

## RO_DOM_15 — The relationship between the administrative validity period and the technical validity period of a technical…

*Why a stated convention.* Dates without a time element mean different instants in different time zones, and a Relying Party in Lisbon and one in Bucharest would otherwise disagree about whether an attestation expiring today is still valid. The convention fixes the day as the Romanian day, and `adm_nbf` and `adm_exp` carry the resulting instants explicitly. The same convention is used for the Romanian PID.

*Why the technical period sits inside the administrative one.* A technical attestation valid beyond the end of the logical certificate it represents would outlive the statement it carries.

*Why the technical instants are whole hours.* An instant to the second in `iat`, `nbf` or `exp` would be shared by the technical attestations issued together in one batch and by few others, so that a Relying Party could tell that two of them belong to the same batch, which requirement ISSU_36 forbids. Rounded to the hour, `iat` and `nbf` are shared by every technical attestation issued in that hour, and `exp` by every one of those issued with the same technical validity period. The hour is also the granularity to which issuance software for [SD-JWT VC] commonly rounds `iat`. The rounding is under review (**N13**): rounding to the beginning of the day, in the local time of Romania, is under consideration.

---

## RO_DOM_16 — Every technical attestation SHALL carry, in the protected header of its signature, the URL from which the…

*Why in the signature header and not as an attribute.* Annex VII, point (h), requires the location of the certificate supporting the seal. [ETSI TS 119 472-1] places it in the `x5u` header parameter, with the certificate digest beside it, and defines no attribute for it. The template for Attestation Rulebooks shows a `trust_anchor` claim for the same purpose; carrying both would give the same information twice, in two places that could diverge, and the binding specification chose the header.

*Why the chain is mandatory although ETSI recommends it.* With the certificate and its chain in the attestation, a Relying Party verifies the seal against its trust anchor without first fetching the certificate from the URL, so that verification does not depend on that URL being reachable when the attestation is presented. The [HAIP] profile also requires `x5c`.

*On the URL, under review.* The URL is embedded in every technical attestation for its whole technical validity period, so it cannot be corrected after issuance. **N3** keeps it open until the hostname is fixed.

---

## RO_DOM_17 — withdrawn (N4)

> **Not settled.** Section 2.6 of the Rulebook, and RO_DOM_17 within it, carry no content in version 0.1, and the identifier is reserved. This document records no reasoning for it.

---

## RO_DOM_18 — A [SD-JWT VC]-compliant attestation SHALL use the Verifiable Credential Type `urn:ro:mai:domicile:1`, SHALL…

*Why a URN in the Ministry's namespace.* The `vct` must be unique in the ecosystem. A URN under the Ministry's name is unique by construction and does not imply that it can be dereferenced; the Type Metadata is located through the Credential Issuer metadata and its integrity guaranteed by `vct#integrity`, which [ETSI TS 119 472-1] requires.

*Why it extends nothing.* There is no EU-wide type for a domicile to extend.

---

## RO_DOM_19 — In a [SD-JWT VC]-compliant attestation, DGEP SHALL make selectively disclosable every claim marked MUST in…

*Why the User's data is disclosable.* The attestation exists to let a User prove their domicile, or part of it, and nothing more. Every datum about the User is disclosable so that a Relying Party receives only what it asks for and the User approves.

*Why the administrative dates are disclosable.* `adm_nbf` and `adm_exp` are the same for every technical attestation of a logical certificate, so a presentation that carries them tells two Relying Parties that their two Users may be one. A Relying Party that checks the administrative validity period asks for `adm_exp`, as RO_DOM_27 (Chapter 4, under review) requires it to; one that does not need it should not receive it.

*Why `category` and `jti` are not.* Neither says anything about the User, and the identifier is random for each technical attestation. A Relying Party needs `category` to know what it has received, and Annex VII requires both to be part of the attestation. Making them disclosable would let a presentation omit what the Relying Party must see, and would protect nothing.

*Why `iss` and `iat` are carried.* Issuance software for [SD-JWT VC] commonly sets both in every attestation it issues, and [SD-JWT VC] provides for both; [ETSI TS 119 472-1] leaves `iat` optional and sets no requirement on `iss`. Requiring them lets DGEP issue with such software without departing from this Rulebook, and costs nothing in privacy: `iss` identifies DGEP, which the qualified certificate in `x5c` identifies in any case, and says nothing about the User.

*Why `iat` is disclosable.* It says when the User obtained the technical attestation. No Relying Party needs that to rely on the attestation, whose validity is expressed by `nbf` and `exp` and by the administrative dates, so it is disclosed only when asked for and approved. `sub` is not carried: the attestation carries no identifier of the User.

---

## RO_DOM_20 — The `domicile_address` claim SHALL be a JSON object whose members are those of RO_DOM_08, under the following…

*Why the member names of RO_DOM_08.* The members carry the names Chapter 2 gives them, so that the claim and Chapter 2 of the Rulebook use one vocabulary. `country` and `locality` are also names of the `address` claim of OpenID Connect, which implementers of the remote presentation protocols already know, as ARB_08 recommends. The county is named `county` rather than `region`, the OpenID Connect name for a first-level subdivision, because the county is what it carries, and a User or a Relying Party reading `region` could take it for something else. `county_locality` groups `county`, `sector` and `locality` as the note to ARB_30 provides. `full_address` departs from the OIDC name `formatted` for the reason given under RO_DOM_08.

*Why not the registered `address` claim itself.* The `address` claim denotes a postal address, not a legal domicile, and does not carry a sector. Adding a member to a registered claim would change its meaning for everybody who reads it. A Private Name of this type does neither.

---

## RO_DOM_21 — DGEP SHALL author and publish Type Metadata for `urn:ro:mai:domicile:1`, as defined in Chapter 6 of [SD-JWT VC].

*Why mandatory.* ARB_31 recommends Type Metadata. [ETSI TS 119 472-1] requires `vct` to point to it and the attestation to carry its integrity, so in practice there is no attestation without it. Making it mandatory in the Rulebook, with Romanian and English display entries and the selective-disclosure metadata, means that a Wallet Unit of any Wallet Solution can render the attestation and its claims correctly in either language.

---

## RO_DOM_22 — DGEP SHALL publish this Rulebook in the catalogue of attestation rulebooks, complying with the applicable…

*Why.* Requirement ISSU_33b obliges every Wallet Provider to support attestations conforming to schemes registered in the catalogue of schemes. Registration is the route by which Wallet Solutions outside Romania learn of the attestation and support it, and its value for use in other Member States depends on that.

---

## RO_DOM_29 — Romania SHALL notify DGEP to the Commission as a public sector body issuing PuB-EAAs, as Article 45f(3) of…

*Why notification matters.* A PuB-EAA is recognised as such because its provider appears in the List of Trusted Entities of PuB-EAA Providers, compiled from the Member States' notifications. Without the notification, a Relying Party has no trust anchor against which to verify the seal, and the attestation has no more standing than any signed document. The conformity assessment report required by Article 45f(3) is part of the notification, and is a lead-time item in its own right.

---

## RO_DOM_30 — DGEP SHALL be registered in the Romanian registry established under Topic 27 in Annex 2 of the ARF as a…

*Why the type identifier.* Registering the Verifiable Credential Type is what states, in the registry, that a Service of DGEP issues the attestation.

---

## RO_DOM_31 — Every technical attestation SHALL be sealed by DGEP with a qualified electronic seal.

*Why a seal and not a signature.* DGEP is a legal person, and a qualified electronic seal is the instrument the European Digital Identity Regulation provides for one. Annex VII, point (g), requires a qualified signature or seal.

*Why the specific certificate content.* Article 45f(1)(b) requires the certificate supporting the seal of a PuB-EAA to state, in a form suitable for automated processing, that the issuing body is responsible for the authentic source, to identify that source, and to identify the law establishing that responsibility. That is how a Relying Party in another Member State knows that DGEP is entitled to attest what RNEP records, without knowing Romanian law.

---

## RO_DOM_32 — The attestation SHALL be revocable.

*Why revocable.* A certificate has to stop being relied on before its expiry date when the User obtains a new one, when the User asks, when its security is compromised, or when the Wallet Unit holding it is revoked. The alternative under VCR_01b — attestations valid for 24 hours or less — would require the Wallet Unit to obtain a new attestation every day and DGEP to issue one every day for every User.

*Why no suspension.* Annex II of [CIR 2024/2979] forbids any status other than revoked or not revoked for a PuB-EAA, and makes revocation permanent. A suspended domicile has no meaning.

---

## RO_DOM_33 — The URL at which Relying Parties and other entities can retrieve the Attestation Status Lists is to be…

*Why open.* The URL is embedded in every technical attestation and cannot be corrected after issuance; it is also notified to the Commission. It is held open under **N8** until the hostname is fixed, together with the URL under **N3**.

---

## RO_DOM_34 — DGEP SHALL revoke every technical attestation of a logical certificate of domicile, without undue delay, where…

*Why the replacement of the identity document is not a ground.* The identity document is not carried (RO_DOM_10), so its replacement changes nothing the attestation states.

*Why the Wallet Unit's revocation revokes.* An attestation in a Wallet Unit the Wallet Provider has revoked can no longer be trusted to be under the User's control. DGEP is required to publish its policy on the point, and the safer policy is the one stated.

*Why DGEP checks the Wallet Unit every 24 hours.* Ground (c) can be acted on only if DGEP looks: a Wallet Provider does not notify the providers of the attestations in a Wallet Unit it revokes. The Wallet Instance Attestation and the Key Attestation presented at issuance carry the status information to look at. The interval is the one the law sets for a provider of person identification data, and it matches the exemption in RO_DOM_34 for a technical attestation with less than 24 hours to run.

*On the grounds, under review.* The grounds listed are those identified so far; others are being analysed, and **N9** keeps the list open.

---

## RO_DOM_35 — A change of domicile does not affect the Romanian PID, which carries no address, and does not of itself…

*Why say so about the PID.* The question arises naturally — the domicile changes, the identity card is replaced, is the PID revoked? It is not, because the PID carries no address and nothing in it changes. Saying so prevents an implementer from building a cascade between the two that the Rulebooks do not require.

