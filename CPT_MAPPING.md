# CPT Code & ACGME Category Reference

Mappings from procedure → CPT code → ACGME defined category, built from real Stanford
neurosurgery case logs. **This is a living reference** — when you (or Claude) confirm a new
mapping during an upload, append it here so the next resident benefits.

> ⚠️ These are common-case mappings, not gospel. A case can carry **multiple CPT codes**
> (separate with `;`). When a procedure isn't here or you're unsure, pick the best code,
> mark the row `NeedsReview = Yes`, and confirm with the resident before uploading.

---

## Epilepsy / Functional
| Procedure | CPT | ACGME Category |
|---|---|---|
| sEEG (stereo EEG depth electrodes) | 61760 | Cranial: Epilepsy |
| VNS (vagus nerve stimulator) | 64568 | Cranial: Epilepsy |
| DBS (deep brain stimulation) | 61863 | Cranial: Functional |
| LITT (laser interstitial thermal therapy) | 61736 | Cranial: Epilepsy |
| IPG placement/replacement | 61885 | Peripheral Device Management |
| Craniotomy for FCD / tuber resection | 61510 | Cranial: Epilepsy |
| Hemispherotomy | 61542 | Cranial: Epilepsy |

## Hydrocephalus / CSF Diversion
| Procedure | CPT | ACGME Category |
|---|---|---|
| VPS — new shunt | 62223 | Pediatric: CSF Diversion |
| Shunt revision | 62180 | Pediatric: CSF Diversion |
| EVD placement | 61210 | Pediatric: CSF Diversion |
| VAD (ventricular access device) | 61210 | Pediatric: CSF Diversion |
| Ommaya reservoir | 61210 | Pediatric: CSF Diversion |
| Lumbar drain | 62272 | Spinal |

## Spine / Tethered Cord
| Procedure | CPT | ACGME Category |
|---|---|---|
| Tethered cord release (TCR) | 63200 | Pediatric: Spinal |
| Myelomeningocele repair | 63704 | Pediatric: Spinal |
| Chiari decompression | 61343 | Pediatric: Spinal |
| Laminectomy / Laminoplasty | 63045 | Spinal |
| Lumbar laminectomy / discectomy | 63047 | Spinal (Lumbar discectomy) |
| Posterior cervical decompression + fusion | 63045;22600 | Posterior cervical decompression/stabilization |

## Tumor
| Procedure | CPT | ACGME Category |
|---|---|---|
| Craniotomy for brain tumor | 61510 / 61512 | Cranial: Tumor (61512 = meningioma/supratentorial) |
| Craniectomy for skull lesion | 61500 | Cranial: Tumor |
| EEA (endoscopic endonasal approach) | 62165 | Cranial: Tumor Sellar |
| Stereotactic biopsy | 61750 | Cranial: Tumor |

## Vascular
| Procedure | CPT | ACGME Category |
|---|---|---|
| Craniotomy for AVM / cavernoma | 61684 | Cranial: Vascular |
| EC-IC bypass | 61711 | Cranial: Vascular |
| Retrosigmoid craniotomy | 61305 | Cranial: Trauma/Other |

## Trauma
| Procedure | CPT | ACGME Category |
|---|---|---|
| Craniotomy for SDH evacuation | 61312 | Cranial: Trauma |
| Craniotomy for trauma (general) | 61312 | Cranial: Trauma |

## Craniosynostosis
| Procedure | CPT | ACGME Category |
|---|---|---|
| Suturectomy (endoscopic) | 61550 | Pediatric: Cranial Trauma/Other |
| Suturectomy (open) | 61558 | Pediatric: Cranial Trauma/Other |
| FOA (fronto-orbital advancement) | 61556 | Pediatric: Cranial Trauma/Other |

## Peripheral Nerve
| Procedure | CPT | ACGME Category |
|---|---|---|
| Nerve transfer | 64910 | Peripheral Nerve |
| Nerve repair | 64856 | Peripheral Nerve |

## Other / Non-Tracked
| Procedure | CPT | ACGME Category |
|---|---|---|
| Muscle / nerve biopsy | 20200 | Non-Tracked |
| Scalp lesion excision | 61500 | Cranial: Tumor |
| Scalp wound washout / closure | 12001 | Non-Tracked (does not count toward graduation) |
| Lumbar puncture | 62270 | Lumbar Puncture |

---

## Stanford Sites
| Site Name (use exact string in ACGME) | Patient Type |
|---|---|
| Lucile Salter Packard Children's Hospital at Stanford | Pediatric |
| Stanford Health Care | Adult |
| Veterans Affairs Palo Alto Health Care System | Adult |
| Kaiser Permanente Medical Center (Redwood City) | Adult |
| Santa Clara Valley Medical Center | Adult |

> Residents at other programs: replace this table with your own institution's sites.

---

## Attending name notes
The ACGME `Attendings` dropdown is an exact-match searchable list. Spelling must match
ACGME's records (e.g. "Maher" not "Mahar"). If an attending isn't found, search the dropdown
with the resident and use the exact label ACGME shows.
