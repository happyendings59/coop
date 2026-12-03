# Grid Dispatch Record: a verifiable log of dispatch instructions and settings changes

> © 2026 Kenneth William Mayle. Licensed under CC BY 4.0: https://creativecommons.org/licenses/by/4.0/.

**Status: PROPOSED, NOT APPLIED.** Direction approved by Kenny 2026-12-02 11:58 PM CST (GDR1 items 1 to 7 and 9, see the end); nothing is built for a utility. Plan drafted 2026-12-01 11:10 PM to 2026-12-02 CST from Kenny's idea of 2026-12-01 (thread "Spec verifiable grid dispatch record"). Nothing here is built, tested with a utility, or reviewed by a NERC compliance professional. Sources were read on 2026-12-02 unless marked otherwise; anything marked **not checked** was not read and must not be relied on.

Open-questions list: code **GDR1**, at the end.

---

## 1. What it is, in one paragraph

Utilities already run dynamic control: ADMS and DERMS platforms coordinate DER, tap changers, capacitors and regulators. What they do not offer, as far as this research found, is an **independently verifiable** record of who ordered what and when. The Grid Dispatch Record (GDR) is that record: every DER dispatch instruction and every protective-relay or LTC settings change is signed by whoever issued it, appended to a hash-chained, append-only log, cosigned by independent witnesses, and periodically timestamped by an outside party. Nobody, including the utility that runs it, can later rewrite, reorder, backdate or quietly delete an entry without the change being detectable by anyone holding an earlier checkpoint.

## 2. Settled design decisions (not reopened here)

1. **The log is never in the control loop.** It observes and records. It sends nothing to a field device, sits outside any protection scheme, and a GDR outage changes nothing on the grid.
2. **Protection stays deterministic.** No economic signal, vote or contract ever changes a protective setting. Settings changes are only *recorded*.
3. **No blockchain in the path.** The build is a locally signed, hash-chained log. Anchoring a checkpoint hash to a public chain is optional and only for third-party timestamping.
4. **DAO governance applies to policy, never to real-time actions.** Among independent asset owners, sharing the *capability* (the log, the software, the witness network) is fine; sharing *price-setting* is the antitrust line and is out of scope.

## 3. How this extends the 5PM coop spec (reuse, not a new start)

The coop repo already has most of the conceptual layer, as spec text (no code yet):

| Coop piece | Where | Used here as |
|---|---|---|
| Signer registry (who may sign which facts, credential, validity) | [core.md §4.1](core.md) S1 to S3 | The registry of issuer keys: operators, systems, engineers, witnesses |
| Honest labels, P7 ("every attestation shows who actually signed it") | core.md §1 | Every record names the real signer; a system key never poses as a person |
| Fingerprint off-chain records, D2/D3 | core.md §2 | Only hashes leave the utility; content stays inside (CEII) |
| Signed event records, anchored hashes, JC1/JC2 | core.md §13.1 | Exactly this pattern, applied to grid events |
| Chain-agnostic, published criteria, migration | core.md §9 | The optional anchor is swappable (RFC 3161 TSA, Bitcoin via OpenTimestamps, other) |
| Governance layers with time-lock | core.md §10 | Policy changes (which events are mandatory, witness admission) |
| `state_hash_chain`, append-only | [document-delivery.md](document-delivery.md) | Same append-only idea; GDR uses a Merkle tile log instead of per-object chains |

What is new here: the grid event schema, the passive attach points, the witness cosigning, and the audit evidence mapping. Approved 2026-12-02 (GDR1 item 1): this file is `spec/grid-record.md`, and core.md §13.1 links to it.

## 4. Existing standards that already do most of the hard parts

Kenny's requirement: interoperate with what the industry runs, invent no protocol. The record format and log should be an existing IETF standard, and the attach points should be the existing utility protocols.

### 4.1 The log itself: IETF SCITT, RFC 9943 (read 2026-12-02)

[RFC 9943, *An Architecture for Trustworthy and Transparent Digital Supply Chains*](https://www.rfc-editor.org/rfc/rfc9943.html), Standards Track, June 2026. Its terms map one to one onto this project:

- **Signed Statement**: "an identifiable and non-repudiable Statement about an Artifact signed by an Issuer." Here: a dispatch instruction or a settings change.
- **Transparency Service**: "an entity that maintains and extends the VDS and endorses its state." Here: the GDR log.
- **Receipt**: a COSE signed proof that a statement is in the log.
- Non-equivocation: "all proofs provided by the TS to Relying Parties are produced from a single VDS." Auditability: "Anyone with access to the TS can independently verify its consistency."
- Scope: written for software supply chain, but it states the specification "is applicable to any other type of supply chain statements."

Proposal: GDR **is** a SCITT Transparency Service profile for grid events. That gives a standards-track format (COSE signatures, receipts) instead of a home-made one, and every SCITT verifier can check GDR receipts.

Only about half of RFC 9943 was read verbatim; the later sections (registration policy details) were not checked.

### 4.2 The utility protocols it must listen to

| Surface | What was confirmed | Source, date read | Role for GDR |
|---|---|---|---|
| IEEE 1547-2018 DER interface | DER "must include a standardized SunSpec Modbus, IEEE 2030.5, or IEEE 1815 (DNP3) communication interface" | Sandia, [OSTI 1825962](https://www.osti.gov/biblio/1825962), 2026-12-02 | The three DER control paths GDR must decode |
| DER protocol security | "security requirements for these standardized communication protocols are not comprehensive"; recommends common data-in-transit requirements | Sandia SAND2020-12704, [OSTI 1813646](https://www.osti.gov/biblio/1813646), 2026-12-02 | Why a signed record adds something the wire protocols don't |
| IEC 61968-5:2020 (CIM, DER optimization) | Covers "enterprise integration of DERMS functions": DER group creation, status, forecast, **dispatch**, ramp rate, connect/disconnect. Communication with individual DER is out of scope | [IEC webstore 60069](https://webstore.iec.ch/en/publication/60069), 2026-12-02 | The utility-side dispatch message GDR should record (what the DERMS ordered, before protocol translation) |
| IEC 61850 + IEC 62351 | 62351-3 TCP/IP profiles, -4 MMS, -5 IEC 60870-5 and DNP3, -6 GOOSE and SV, -8 RBAC, -9 key management, -14 "Cyber Security Event Logging. Based on Syslog" | [IEC SyC-SE overview](https://syc-se.iec.ch/?p=4765) and [IEC 61850 cybersecurity page](https://iec61850.dvl.iec.ch/what-is-61850/61850-cybersecurity), 2026-12-02 | 62351-8 roles become GDR signer roles; 62351-14 syslog events are an input feed; 62351-9 is the PKI to align with |
| IEC 61850 SCL configuration | LF Energy **CoMPAS**: "open source software components for IEC 61850 profile management and configuration of power industry protection, automation, and control systems." Stage "Early Adoption". Repos Apache-2.0, Java and TypeScript (e.g. `compas-scl-data-service`, `compas-open-scd`) | [lfenergy.org/projects/compas](https://lfenergy.org/projects/compas/), [github.com/com-pas](https://github.com/com-pas/), 2026-12-02 | The natural place to hook SCL/CID change signing, contributed upstream |
| OPC UA audit events | `AuditUpdateMethodEventType` records MethodId, InputArguments, optional OutputArguments and StatusCodeId; guidance says subtypes "should not introduce additional fields" | [OPC 10000-5 §6.4.27](https://reference.opcfoundation.org/specs/OPC-10000-5/6.4.27), [OPC 11030 §15](https://reference.opcfoundation.org/specs/OPC-11030/15), 2026-12-02 | If an ADMS exposes OPC UA, GDR subscribes to its audit events read only, with no custom fields |
| IEEE 1686-2022 (IED cybersecurity) | Active standard, published 2023-02-01; scope covers "access, operation, configuration, firmware revision and data retrieval from an IED". A third-party mapping lists clause 5.2 Audit Trail and 5.4 Configuration Management. The standard's own text is paywalled and was **not read** | [IEEE SA](https://standards.ieee.org/ieee/1686/7207/), [OSA mapping](https://opensecurityarchitecture.org/frameworks/ieee-1686/coverage), 2026-12-02 | IEDs already keep a local audit trail; GDR copies its hashes off the relay so the local log can't be the only copy |
| IEC 60870-5-104, DNP3 Secure Authentication, IEC 61970 (transmission CIM), IEEE 2030.5 message details | **not checked** | | To read before the lab build |

### 4.3 NERC CIP: what an auditor asks for today (read 2026-12-02)

- **CIP-010-4** ([PDF](https://www.nerc.com/pa/Stand/Reliability%20Standards/CIP-010-4.pdf)): R1 baseline per High/Medium BES Cyber System (OS/firmware, intentionally installed software, custom software, ports, patches); 1.2 "Authorize and document changes that deviate from the existing baseline configuration", evidence "A change request record and associated electronic authorization"; 1.3 update the baseline "within 30 calendar days"; R2 monitor at least every 35 calendar days (High only).
- **CIP-010-5** ([PDF](https://nerc.com/pa/Stand/Reliability%20Standards/CIP-010-5.pdf)): Board approved 5/9/2024. Drops the baseline list and the 30 day update; R1 Part 1.1 "Authorize changes that affect Applicable Systems" where changes alter cyber security controls, evidence "Change records documenting the authorization"; R2 monitoring "at least once every 35 calendar days" for unauthorized changes. Retention three calendar years. **Whether v5 is effective yet was not confirmed**; check the Project 2016-02 implementation plan and the FERC docket.
- **WECC failure points** ([PDF](https://www.wecc.org/sites/default/files/documents/program/2024/CIP-010-4%20Controls%20Guidance%20and%20Compliance%20Failure%20Points.pdf), Aug 2024, guidance not a standard) ask: "What methods does your entity use to ensure the integrity of baseline records?" and flag "Failure to clearly define or communicate start and end dates". A signed, witnessed, timestamped log answers both directly.

**Important limit, Kenny's own point from /stop-calling-it-firmware/:** CIP-010's baseline is OS, firmware, software, ports and patches. Protection settings (setpoints, logic) are not in that list in the text read. So a relay *settings* record does not by itself satisfy a CIP-010 requirement; settings change control likely sits under the PRC standards (protection system maintenance and coordination), which were **not checked**. GDR is useful evidence for both, but the plan must not sell settings logging as "CIP compliance".

## 5. Threat model

### 5.1 What it prevents (makes detectable)

1. **After-the-fact rewriting** of an instruction or settings change by anyone, including the log operator. Any change breaks the Merkle root that witnesses already cosigned.
2. **Backdating and reordering.** Order is fixed by log index; time is bounded by the outside timestamp on the next checkpoint.
3. **Silent deletion** of a logged entry. The tree size only grows; a missing leaf fails a consistency proof.
4. **Equivocation**, showing the regulator one history and the DER owner another. Witnesses only cosign a checkpoint consistent with the one they cosigned before.
5. **Repudiation by the issuer.** The signer's key, tied to a person or system in the registry, signed it.
6. **Single-copy evidence loss.** Relay audit trails roll over; historians get purged. Hashes in the log survive both.

### 5.2 What it does not prevent (say this in every pitch)

1. **Lies at the moment of signing.** A false instruction, signed, is recorded faithfully as a false instruction.
2. **Omission.** An event never submitted is not in the log. Mitigation, not cure: a passive tap that records what actually went over the wire, cross-checked against what the ADMS signed (§7.3), and sequence counters per source so gaps are visible.
3. **A stolen key used before revocation.** The log shows the key signed it, not who held it. Mitigation: per-person hardware keys, short-lived system certificates, revocation entries in the log itself.
4. **Anything in real time.** It does not block a bad command, detect a cyber attack in progress, or protect a relay. Protection and IDS stay where they are.
5. **Confidentiality.** The public side holds only hashes and checkpoints. Contents stay inside the utility, but a weak hash of a guessable value (a single setpoint) can be brute forced, so each leaf carries a random salt (§6).
6. **Collusion of the operator with every witness.** Witness independence is the whole guarantee; with one witness the property is weak.

## 6. Record schema (proposed)

Each entry is a SCITT Signed Statement: a COSE_Sign1 envelope over a deterministic CBOR payload. Field names follow CIM where a CIM name exists; nothing is invented that CIM or IEC 61850 already names.

```text
GridEvent {
  schema        "gdr/0.1"
  kind          dispatch | settings_change | settings_readback | firmware_change |
                key_event | log_note
  issued_at     UTC, from the issuing system, with its clock source
  issuer        signer id from the registry (core.md §4.1) + role (IEC 62351-8 role name)
  on_behalf_of  optional: the person who approved, if the issuer is a system
  subject       mRID (CIM) or IEC 61850 IED name + logical device; for DER, the DER or DER group mRID
  source_seq    monotonic counter per issuing source (gap detection)
  correlation   change ticket id / dispatch id / ADMS command id (opaque, utility's own)

  dispatch {            # kind = dispatch
    function          e.g. IEC 61968-5 DER group dispatch, 2030.5 DERControl, DNP3 analog output
    target_values     setpoints as sent, SI units
    window            start, end, ramp
    reason_code       utility's own code list, published in the registry
  }
  settings {            # kind = settings_change | settings_readback | firmware_change
    file_kind         SCL CID/ICD/SCD, vendor settings file, firmware image
    before_sha256     hash of the file read back before the change (null if none)
    after_sha256      hash of the file approved / installed / read back
    tool              e.g. CoMPAS version, vendor tool name and version
    approval_ref      correlation of the approval entry this change executes
  }
  payload_salt   32 random bytes (blocks brute force of small values)
  payload_ref    where the full content lives inside the utility (never published)
}
```

Rules:

- **G1.** The log stores the signed statement; contents that are CEII stay in the utility's store and only `payload_ref` plus hashes are visible outside.
- **G2.** A settings change produces at least three entries: approval (engineer), installation (tool or technician), and readback from the IED (system). A change is "closed" only when the readback hash equals the approved hash. This is the two-man rule and the drift check in one place.
- **G3.** A periodic readback (proposed monthly, inside CIP-010's 35 day monitoring rhythm) logs every IED's current settings hash. Any readback that matches no approved hash is an alarm for a human, never an automatic action.
- **G4.** Units SI (core.md §12).

## 7. How it attaches without touching protection

All attach points are **read only**. The strongest version receives data through a one-way path (network tap or data diode) so no GDR component can send a packet toward the field.

1. **ADMS / DERMS side (the instruction).** Subscribe to what the platform already emits: OPC UA audit events where the platform exposes them, or the CIM enterprise messages (IEC 61968) on the utility's service bus. The platform's service key signs (or GDR signs on its behalf, labeled as such per P7). The operator who issued the dispatch is named in `on_behalf_of`.
2. **Field side (what actually went out).** A passive tap at the head end decodes DNP3, IEC 60870-5-104, IEC 61850 MMS and IEEE 2030.5 and logs what was actually transmitted. Open decoders exist (§9). This is the omission check: an instruction on the wire with no matching signed ADMS entry, or the reverse, is flagged.
3. **Settings side.** Hook the settings management workflow at three points: the engineering tool when a file is approved (CoMPAS for SCL; vendor tools via export), the deployment step, and readback. No GDR component writes settings.
4. **Security event feed.** IEC 62351-14 syslog and IED audit trails (IEEE 1686) are hashed in batches.

Where it sits relative to the CIP perimeter matters: a GDR collector inside an Electronic Security Perimeter likely becomes a Protected Cyber Asset or EACMS with its own CIP obligations. Proposal: keep the collector outside the ESP, fed one way, and keep only the passive tap inside. **Not checked** with a CIP auditor; this is the first question for one.

## 8. Keys: who holds them

| Key | Held by | Where | Rotation / revocation |
|---|---|---|---|
| Person signing keys (operators, protection engineers, technicians) | Each person | Hardware token (smart card or FIDO-class device with signing); never a file | Revoked on role change; revocation is itself a `key_event` entry |
| System keys (ADMS service, settings tool, readback collector, tap) | The utility | HSM or TPM on the host | Short-lived certificates from the utility's IEC 62351-9 aligned PKI |
| Log key (signs checkpoints) | Log operator | HSM | Published in the registry; rotation announced in-log |
| Witness keys | **Independent parties**: e.g. the state commission, a G&T co-op or peer utility, an auditor, a DER owners' association | Their own HSMs | Each witness publishes its key; admission is a governance action (core.md §10) |
| Timestamp authority | Outside RFC 3161 TSA, plus optional Bitcoin anchor via OpenTimestamps | Theirs | Swappable under core.md §9 |

The utility keeps control of its operating keys. The guarantee comes from witnesses it does not control.

## 9. Software: reuse first, contribute upstream

| Need | Existing open software | Language, license | Status read 2026-12-02 |
|---|---|---|---|
| Append-only Merkle log | [transparency-dev/tessera](https://github.com/transparency-dev/tessera) | Go, Apache-2.0 | README: "production ready since the Beta release (v0.2.0)"; migration storage beta |
| SCITT format | RFC 9943 / COSE | standard | read |
| Bitcoin anchoring profile for SCITT | [draft-fassbender-scitt-time-anchor](https://datatracker.ietf.org/doc/html/draft-fassbender-scitt-time-anchor-05) | individual draft, Informational, "not endorsed by the IETF" | read; use only as optional |
| SCL configuration management | LF Energy CoMPAS | Java/TypeScript, Apache-2.0 | Early Adoption |
| IEC 61850 MMS/GOOSE decode | [libiec61850](https://github.com/mz-automation/libiec61850) | C, GPL-3.0 or commercial | README: "read-only archive", pull requests not accepted; TLS (62351-3/4) supported |
| DNP3, IEC 104, OPC UA, 2030.5 decoders | opendnp3, lib60870, open62541, others | **not checked** | check license and maintenance before use |
| Witness network, RFC 3161 tools, OpenTimestamps | transparency-dev witness, OpenSSL ts, OpenTimestamps | **not checked** | |

Language: the log server is Go because Tessera is; rewriting it in C++ would be new work with no benefit. Proposed C++ only for the new pieces that run near the field: the passive tap decoder glue and a small standalone **verifier** an auditor can run offline (OpenSSL or libsodium for signatures). No hardcoded IPs or paths; all endpoints come from config.

Upstream contributions: a grid-event SCITT profile (IETF, as an Informational draft), a CoMPAS plugin that emits signed approval entries, and tap decoders to whichever DNP3/104 projects accept PRs. libiec61850 does not accept PRs, so changes there stay as a documented patch set or go to MZ Automation as a request.

## 10. What an auditor or regulator would accept

Facts read: CIP-010 accepts "change records documenting the authorization" and "A change request record and associated electronic authorization" as evidence, retained three years, and WECC asks how integrity of baseline records is ensured. Nothing read says an auditor *requires* cryptographic integrity.

So the honest position:

1. GDR produces records of a kind auditors already accept (change records with electronic authorization), with integrity they can verify themselves using the offline verifier and a witness-cosigned checkpoint.
2. It is **supporting evidence**, not a compliance program. The utility's documented process is still the thing being audited.
3. For settings, map entries to the PRC standards once read (not checked).
4. For courts and commissions: whether hash-verified records self-authenticate (for example the federal evidence rule on records certified by hash) was **not checked**; ask counsel.

## 11. Who buys it, and what stands in the way

Buyers, in order of how likely (Claude's judgment, not market research):

1. **DER owners and aggregators** who get curtailed and want proof of what they were told and when, for compensation disputes. They can't run the log but can be witnesses and demand receipts.
2. **State commissions and ISOs** who arbitrate those disputes and want a record the utility can't edit.
3. **Co-ops and municipals** that run DERMS and want cheap, credible change records; often smaller CIP footprints (registration status varies, not checked).
4. **Insurers and wildfire or outage investigators** who need to know what settings were live at a time. Not checked as a market.
5. **Large IOUs.** Least likely first buyer; they already have vendor logs and long procurement.

Obstacles:

1. **No mandate.** Nothing read requires an independent record; without a rule or a dispute, it is a nice-to-have.
2. **CIP scope creep.** Anything new near the ESP adds compliance work, which is the main cost a utility will see.
3. **CEII and data sharing.** Even hashes and metadata leaving the utility needs legal review.
4. **Vendor lock in.** ADMS and settings tools are vendor ecosystems; integration depends on what they export.
5. **Witness recruitment.** The property only exists with independent witnesses, and nobody is paid to be one yet.

## 12. Vendor ecosystems (named honestly)

| Vendor | Confirmed 2026-12-02 | GDR sits beside |
|---|---|---|
| **ABB / Hitachi Energy** | ABB sold 80.1% of Power Grids to Hitachi (completed 2020, terms announced Dec 17, 2018) and the remaining 19.9% in Q4 2022 ([ABB](https://new.abb.com/news/detail/64657/abb-completes-divestment-of-power-grids-to-hitachi), [ABB](https://new.abb.com/news/detail/98507/abb-completes-sale-of-remaining-stake-in-hitachi-energy-to-hitachi)). So the ADMS Kenny may remember as ABB's is now **Hitachi Energy Network Manager ADMS** (SCADA, OMS, "supports distributed energy resource (DER) optimization"; [press release 11.11.2026](https://www.hitachienergy.com/news-and-events/press-releases/2026/11/hitachi-energy-recognized-as-a-leader-in-the-2026-idc-marketscape-for-worldwide-advanced-distribution-management-systems)). ABB itself still does distribution grid automation: its Distribution Solutions division bought Netcontrol ("SCADA, RTU and engineering services"; [ABB](https://new.abb.com/news/detail/134832/abb-completes-netcontrol-acquisition-expanding-grid-automation-offering-for-utilities), date not on page). ABB relay products and their settings tool: **not checked**. | Network Manager's outbound messages (ADMS side); ABB relay settings exports (settings side) |
| **SEL** | SEL-5045 acSELerator Team is "No longer in production"; SEL recommends DMA on Blueframe, which collects "device settings, and property information" and "device audits" ([selinc.com](https://selinc.com/products/5045/)) | DMA's settings collection as a readback source |
| Siemens, GE Vernova, Schneider Electric, Oracle and other ADMS/DERMS vendors | **not checked**; Hitachi's release says IDC "assessed eight ADMS providers" without naming them | same attach pattern, to be confirmed per vendor |

GDR replaces none of them.

## 13. What it would cost (before he commits)

All dollar figures below are Claude's estimates, **not quotes**; no prices were read.

| Phase | Scope | Cash | Time |
|---|---|---|---|
| **0. Cheapest credible route (recommended first)** | No new product. Hash settings exports and dispatch logs into an existing transparency log (Tessera) on Hick, timestamp checkpoints with a free RFC 3161 TSA, one outside witness (a friend's machine). A script, not a system. Demonstrates the property end to end | ~$0 (existing hardware) | a few evenings |
| 1. Lab demo | Tessera log, SCITT envelopes, simulated DERMS (OPC UA), simulated IED (libiec61850 sample server), DNP3 simulator, tap decoder, C++ offline verifier, CoMPAS approval hook | ~$0 to a few hundred (a spare mini PC, a hardware token) | 1 to 3 months part time |
| 2. Pilot with one co-op or muni | Real ADMS export, one substation readback, 2 to 3 witnesses, CIP review | engineering time plus a compliance consultant; HSMs; likely tens of thousands, **not priced** | 6 to 12 months, mostly the utility's schedule |
| 3. Product | Vendor integrations, support, certification as needed | not estimated | |

Cheaper route flagged plainly: for most of the value, **write-once storage plus RFC 3161 timestamps** gets tamper evidence for very little. What it lacks is non-equivocation (witnesses) and a standard receipt format. Phase 0 tests whether the extra matters to anyone before building it.

Credits: this plan was written directly rather than by Ollama on Hick because every claim had to come from a live source, which a local model without web access would make up. Phase 0 and 1 code drafting can go to the Hick coder.

## 14. Governance (policy only)

Per core.md §10: which event kinds are mandatory, retention, witness admission and removal, reason-code lists, and anchor choice are policy, set by the participating owners with a time-lock. Nothing governed here touches real-time operation. Participants share the log and software; they do not share or coordinate prices, bids or dispatch economics.

---

## GDR1: answers (Kenny, 2026-12-02 11:58 PM CST)

Yes to 1, 2, 3, 4, 5, 6, 7 and 9. Phase 0 is queued for Ollama on Hick in happyendings59/local-ai-studio `projects/grid-record/`.

- **Item 8 (which ABB):** "not too important"; he remembers PassPort and "maybe an ABB Ventyx". Read 2026-12-03: ABB agreed on May 5, 2010 to buy Ventyx (Atlanta) for "more than $1 billion", software for "asset management, mobile workforce management, energy trading and risk management, energy operations and energy analytics" ([ABB](https://new.abb.com/news/detail/13072/abb-acquires-ventyx-to-strengthen-its-network-management-business)). Neither that page nor TD World's names PassPort, and whether Ventyx went to Hitachi Energy with Power Grids was **not checked**. Design note: a work and asset management system (PassPort class) is where the approval for a settings change usually lives, so it is a fourth attach point for the `approval_ref` entry (§6, G2), read only, like the others.
- **Item 10 (outside reaction):** not sought. Phase 0 needs no outside party.

### Original questions



1. **Home.** Keep this in the coop repo as `spec/drafts/grid-dispatch-record.md`, promoted to `spec/grid-record.md` when you approve it, with core.md §13.1 linking to it. *Recommend yes:* it reuses the signer registry and signed-event rules already there.
2. **Use SCITT (RFC 9943) as the record and receipt format** instead of anything home-made. *Recommend yes:* standards track, generic by its own text, and verifiers already exist.
3. **Use Tessera (Go) for the log and write only the tap glue and offline verifier in C++.** *Recommend yes:* rewriting a production log in C++ is cost with no gain.
4. **Start with Phase 0 (script on Hick, one outside witness, free timestamp)** before any lab build. *Recommend yes:* tests the idea for ~$0.
5. **Don't market settings logging as CIP-010 compliance;** call it supporting evidence and read the PRC standards before claiming anything about settings. *Recommend yes:* CIP-010's baseline is OS, firmware, software, ports and patches, not setpoints (your own firmware-vs-settings argument).
6. **Keep the collector outside the ESP, fed one way.** *Recommend yes,* pending a CIP auditor's view.
7. **First target buyer: DER owners and a commission or co-op, not a large IOU.** *Recommend yes:* they have the dispute and the shortest path.
8. **Which ABB did you mean:** the old ABB grid software (now Hitachi Energy Network Manager), ABB's relays and their settings tool, or both? *Recommend both, Hitachi first* for dispatch and ABB relays for settings.
9. **Anchor:** RFC 3161 TSA by default, Bitcoin via OpenTimestamps optional. *Recommend yes:* the TSA is what auditors know; Bitcoin is a bonus.
10. **Do you have a utility contact from ComEd or Exelon days** who'd give a 30 minute reaction (no names in the repo)? *Recommend yes if you have one:* one real auditor's reaction is worth more than the next month of design.
