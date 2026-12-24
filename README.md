# Cross-Institution Information Sharing — Proposal

Draft for discussion · first written 29 October 2026 · updated 25 December 2026 · Raman

**This is a proposal, not a working system. It is not affiliated with any government.** Overview for general readers: https://one9x.org/information-sharing/

## Summary

Institutions that depend on the same facts about a person should see one consistent version of them: a record changes once, at the authority that owns it, and every institution that relies on it sees the change automatically. This proposal describes a protocol layer for sharing information across institutions, not a new database: each authority keeps its own records, publishes signed events when they change, and a central switch gives institutions permission to read them, using pseudonymous IDs. Records go straight from the authority to the institution. Institutions keep their systems and their authority; citizens, one of the main beneficiaries, stop being the courier between them.

The system has two jobs only: make information available, and keep it consistent. Decisions stay with the institutions and, where judgment is needed, with humans.

## Problem

Every government issues its citizens many documents: a unique ID, passport, birth certificate, mark sheets, degrees, property records, wills. Each department keeps its own copy of who the person is, and departments rarely talk to each other.

- **One change, n updates.** A name correction or a data mismatch means updating every document separately, in person, n times.
- **Life events fan out.** Enrolling a child, a death in the family or a marriage each require chaining documents across several offices, starting from the ID.
- **The burden of proof sits with the citizen.** When records disagree, the institution opens a case and the citizen must collect and submit evidence from other departments.

The problem is not specific to India, but India is the working example throughout.

## Design principles

1. **Information layer, not decision engine.** The system publishes facts. What an institution does with an event is its own workflow; the system never builds workflows for it.
2. **Distributed institutions stay distributed.** There is no mega-institution. Each authority remains the system of record for what it owns.
3. **One owner per attribute.** Name and identity belong to the identity authority (Aadhaar), birth details to the birth registrar, death status to the death registrar, permanent address to the domicile authority. Only the owner can publish a change.
4. **Owners validate.** The issuing authority is responsible for validating an event before publishing, as it is today.
5. **Documents prove what they record, not who you are.** A degree proves scores and completion; it references the person and always shows current identity data on lookup or reissue.
6. **Citizen-centric, institution-driven.** The citizen gets one place to see and act; data moves between institutions machine to machine, with humans in the loop only when needed.
7. **Flip the burden of proof.** On a mismatch, the institution fetches what it needs from the owning authorities and reconciles, keeping the citizen informed.

## Architecture

Permission goes through one central switch while the records stay with the authorities, much as UPI connects many banks while the money stays in them. The switch checks the request and issues a short-lived signed pass. The authority checks the pass, sends the record directly and reports the access.

```
 1. Institution   -- asks for a record ------------> Switch
 2. Switch        -- checks, gives a signed pass --> Institution
 3. Institution   -- shows the pass ---------------> Owning authority
 4. Authority     -- sends the record -------------> Institution
 5. Authority     -- reports the access -----------> Switch
 6. Switch        -- shows the access log ---------> Citizen app
```

| Part | Who | What it does |
| --- | --- | --- |
| Owning authorities | Identity authority, civil registrars, domicile authority, courts, gateways for events abroad | Keep their own append-only log, check passes, send records |
| Central switch | One shared service | Knows who may join and what each type may request, translates pseudonyms, issues short-lived passes, keeps permissions and the access log. Never handles records |
| Institutions | Banks, insurers, universities, tax, transport, pensions | Read what their pass allows, from their own cursor, and run their own workflow |
| Citizen app | The person | Inbox, approvals, access log |

A pass names the institution, the person's pseudonym and the kind of record, and it expires soon. When a citizen withdraws permission, the switch stops issuing passes.

- **Logs are the source of truth.** Each authority's append-only, hash-chained log is both its audit trail and its ordered event stream. An institution's current view is built by replaying it.
- **No central event store.** A subscriber reads directly from each authority it follows, resuming from its own cursor.
- **Adapters, not rewrites.** Like ONDC, the network sits above existing systems; an adapter beside each department speaks the protocol and checks passes.

## Identity and pseudonyms

No institution keys its records on a public number. Each person has a private root secret held by the identity authority in hardware security modules; the Aadhaar number (or any other ID) is only a public pointer to it. An Aadhaar number is printed and photocopied everywhere, so linking every record to it would let anyone with a few leaked databases join a person's whole life, with no way to rotate the number.

- **Per-institution pseudonyms.** When a person enrols with an institution (joins a university, opens an account), the institution gets its own pseudonymous ID for that person, derived from the root and the institution's key. Two institutions cannot link their records directly.
- **Blind translation.** Translation between institutions uses elliptic-curve polymorphic pseudonymization, the scheme used in the Dutch eID system. The switch transforms an encrypted pseudonym into the recipient's pseudonym without ever seeing the root or either plain ID.
- **Stateless.** Translation is math on each request, so the switch's hot path scales horizontally.
- **Rekeying is routine.** When institutions merge or a key leaks, the switch issues one conversion factor and the institution re-maps its records in a batch; old and new IDs are both accepted during the changeover. A root leak triggers a rekey event for that person.

## Consent and access

The citizen consents once per institution; a schema per institution type sets what that consent can ever cover.

- **Schema scopes.** Each institution type has a fixed set of record types it may fetch. A bank can get identity and address; it can never fetch a medical record. The switch enforces this before it issues a pass.
- **Granted access syncs automatically.** Once a citizen lets an institution use their identity, updates to records in its scope flow to it without further approval (a new address reaches the bank).
- **Anything new goes through the citizen.** A new kind of record, or a new institution, needs the citizen's approval. Events reach institutions without the citizen's approval only where the law requires it (death to banks, birth to the population registry). Optional ones, such as a birth reaching an insurer, land in the citizen's inbox, and the citizen decides whether to share.
- **Costly actions need approval.** Anything that changes the citizen's obligations, such as adding a dependent and raising a premium, arrives as a prefilled offer to approve.
- **One-step requests.** A citizen says "add my partner" to an insurer; the insurer follows the marriage link and fetches what it needs. The marriage record is itself the proof.
- **Law enforcement access.** Consent does not only come from the citizen. A law enforcement authority obtains whatever the law requires, such as a court order, and presents it to access records from the concerned department through the same switch. The approval is attached to the access and recorded in the audit log alongside it.
- **Access log.** Every access is logged and visible to the citizen, law enforcement's included: which institution pulled which record, when, and under which consent or legal approval.
- **Court-ordered delay.** Access is shown at once unless the legal approval itself orders a delay. It is still logged immediately. Every delay has an end date, extending it needs a new approval, and the citizen sees the access when it ends.

## Event types and safeguards

The network sees the same events as everyone else, so a single forged record reaches every institution at once. The safeguards limit that blast radius.

| Event kind | How it applies | Example |
| --- | --- | --- |
| Record update | Syncs automatically to institutions with access | Name change, current address |
| Reversible | Institutions freeze rather than close; a revocation event unfreezes | Death record |
| Scheduled | Takes effect on a set date after a public dispute window; auto-triggers if undisputed | Will execution |
| Court order | Triggers a manual workflow at each institution, never an automatic one | Presumption of death revoked |
| Gateway | An outside event is reported to a governing authority, which validates and publishes it | Death abroad, via the embassy |
| Reference rename | One event renames an entity ID; every record pointing to it resolves the new name | Street or district renamed |

History is append-only. Nothing is deleted; mistakes are fixed with correcting events, as in accounting. Disputes are resolved by courts, not the system.

## Dry runs

Each life event below was walked through the model; the last column is what the case taught.

| Life event | Owner who publishes | What happens | Rule it surfaced |
| --- | --- | --- | --- |
| Name change | Identity authority | Every institution with access sees the new name; degrees show it on lookup | Documents reference identity, never copy it |
| Death | Death registrar | Banks, demat, pension and land records freeze and start their own succession workflows | Freeze, don't close; events are reversible |
| Nominee claim | (follows the death event) | Nominations surface to the nominee only after death; they claim everything from one app | Nominations point to the nominee's pseudo ID, not a phone number |
| Newborn | Birth registrar | Birth reaches the population registry; insurer and employer only if the parents share it | Optional sharing goes through the citizen's inbox |
| Marriage | Marriage registrar | Marital status updates; a spouse added to insurance with one request | The link is the proof; no nominee nudges, the system builds no workflows |
| Inheritance | Sub-registrar | Will execution is scheduled with a dispute window; a contest pauses all transfers | Scheduled events with objection periods |
| Missing person returns | Court | Presumption of death revoked; restitution handled by court order | Court orders trigger manual workflows; history is appended, never rewritten |
| Death abroad | Embassy as gateway | Family reports to the embassy, which validates the foreign certificate and publishes | Gateways for events outside the network |
| Moving states | Address authority (current), domicile authority (permanent) | Bank and employer follow current address; voter rolls and domicile follow permanent | Two address attributes, two owners |

## Bootstrapping existing data

Existing records are linked once, by rank, and then locked. Most people never have to act.

1. **Each owner digitizes its own records.** Every authority builds its own database of what it owns.
2. **Link through existing seeds.** Other authorities map their records to a person through the Aadhaar or PAN links most already hold. Where no link exists, the citizen links the record through the system.
3. **Rank authorities per attribute.** Each attribute has a ranked list of sources; for date of birth: birth registrar, then school board, then passport, then Aadhaar. The highest-ranked record wins by default.
4. **A floor per attribute.** Sources below the floor can never be chosen. Aadhaar's date of birth is self-declared or approximate and UIDAI does not treat it as proof of date of birth, so it sits below the floor for that attribute while remaining a valid source for identity and address.
5. **Citizen resolves conflicts.** When records disagree, the citizen picks one of the existing values at or above the floor; never a new value.
6. **The choice locks.** The chosen value becomes canonical, and correction events go to the authorities holding the losing values. Any later change goes through the owning authority's own process.

**Cut-over by birth date.** Under the Registration of Births and Deaths (Amendment) Act, 2023, in force from 1 October 2023, the birth certificate is the single proof of date and place of birth for anyone born on or after that date, backed by a national digital database. Those people start clean. For everyone born earlier, Aadhaar anchors identity and address, and the ranking above settles the rest.

**Below-the-floor cases.** A person whose only records fall below the floor gets a qualifying record issued first, such as a delayed birth registration ordered by the District Magistrate, which then becomes their anchor.

## Technical feasibility

Similar technology already runs at national scale (Estonia's X-Road, India's UPI, ONDC and Account Aggregator). Each challenge below has a proposed answer.

| Challenge | Answer |
| --- | --- |
| Delivery at scale | Pull, not broadcast: subscribers read each authority's log from their own cursor. At-least-once delivery with unique event IDs, so a repeat is ignored. |
| Ordering | Per-person order only. Each event references the event it acts on, so a revocation waits until its death record has been seen, even across different authorities' logs. |
| Offline institutions | A bank that was down reads its backlog from each authority's log when it comes back; nothing is lost. |
| Switch as a privacy hole | Records never pass through the switch. It sees who asks for which kind of record, not the content, and it translates pseudonyms blind. The access log it keeps is still sensitive; see "Open for discussion". |
| Switch availability | Active-active across regions, as NPCI runs UPI. Translation is stateless; the registry, permissions and access log sit in a separate replicated store. Passes already issued work until they expire. |
| Mergers and key leaks | One conversion factor per change, a batch re-map, both IDs accepted during the changeover. |
| Quantum risk | Pseudonyms are not credentials, so a break means linkability, not impersonation. Event signatures and encrypted content move to post-quantum schemes; all keys and formats are versioned for crypto agility. |
| Bulk changes | Addresses reference street and district IDs, so a rename is one event, not millions. A district split is the exception: the authority publishes the reassignment. |
| Legacy departments | As with ONDC, the system is a layer above existing systems: adapters sit beside each department's system, built by licensed integrators. |

## Open for discussion: what the switch keeps

The switch never holds records, but a list of the institutions a person deals with is sensitive in itself: it could show a hospital, a lender or a court.

| Option | Better | Worse |
| --- | --- | --- |
| Everything in one place: members, rules, permissions and the full access log (**current choice**) | Simple to build, check and show to the citizen | The most to lose if it leaks |
| Permissions only | No full history in the middle; each authority keeps its own access log | The citizen app must collect logs from every authority |
| Almost nothing | The most private; authorities keep the permissions too | Hard to see or withdraw everything in one place |

If the current choice stays: how long is the log kept, who may see it and who checks them, can it be encrypted so that only the citizen can read it, and should it be split so that no single organization holds all of it?

Tell us what you would choose, and why, in [Discussions](https://github.com/one9x/information-sharing/discussions).

## Open questions and next steps

Only governments can make departments adopt this, so the deliverable is the specification: the protocol, the event schemas, and a reference implementation. Legal and institutional feasibility come next.

- [ ] Legal: how the DPDP Act and the 2018 Aadhaar judgment shape consent and linking rules
- [ ] Legal: how a right to have data erased fits with logs that are never edited
- [ ] Legal: what a court must show before it can delay telling someone about an access
- [ ] Legal: the mandate each department needs to accept another's events
- [ ] Institutional: incentives for departments with legacy systems and data they guard; the KYC and fraud savings for banks and insurers are the obvious pull
- [ ] Institutional: who runs the switch, and who oversees it
- [ ] Define the attribute ownership map and the per-attribute source rankings and floors
- [ ] Define the schema scopes per institution type
- [ ] Draft the event format and the switch's interfaces
- [ ] Define what a pass contains, and how quickly it stops working when permission is withdrawn

## Taking part

- **Questions, ideas and experiences:** [Discussions](https://github.com/one9x/information-sharing/discussions). Stories about correcting a name or closing accounts after a death are useful too: they show where the design is wrong. Please leave out ID numbers and other private details.
- **A mistake in the text:** open an [issue](https://github.com/one9x/information-sharing/issues) or a pull request.
- **By email:** contact@one9x.org

## Sources

- [PRS Legislative Research: summary of the Registration of Births and Deaths (Amendment) Bill, 2023](https://www.prsindia.org/files/bills_acts/bills_parliament/2023/Bill_Summary_Registration_of_Births_and_Deaths_(Amendment)_Bill_2023.pdf)
- [Business Standard: birth certificate to be a single document from 1 October 2023](https://www.business-standard.com/india-news/birth-certificate-to-be-single-document-for-aadhaar-admissions-from-oct-1-123091400429_1.html)
- [Business Today: UIDAI says Aadhaar proves identity, not date of birth (April 2026)](https://www.businesstoday.in/india/story/uidai-shares-big-update-aadhaar-is-a-valid-id-proof-but-not-a-proof-of-527677-2026-04-27)
- [Eric Verheul: The Dutch eID, on a different pseudonym for each organization](https://www.cs.ru.nl/~everheul/presentations/The_Dutch_eID.pdf)
- [X-Road, the data exchange layer used in Estonia](https://en.wikipedia.org/wiki/X-Road)

## Licence

Licensed under [CC BY 4.0](./LICENSE).
