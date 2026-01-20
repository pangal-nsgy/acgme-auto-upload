# ACGME Case Log Auto-Upload

Automated upload of surgical case logs to ACGME using Claude Code with Chrome browser integration.

## What This Does

Takes a CSV/Excel file of surgical cases and automatically:
1. Maps procedures to appropriate CPT codes (with pediatric designations where available)
2. Generates unique Case IDs
3. Fills out the ACGME web form via Chrome automation
4. Submits each case

## Prerequisites

- **Claude Code** with `--chrome` flag
- **Google Chrome** with "Allow JavaScript from Apple Events" enabled
  - Chrome menu → View → Developer → Allow JavaScript from Apple Events
- **ACGME account** access (must be logged in)

## Quick Start

```bash
# Navigate to this directory
cd /path/to/acgme-auto-upload

# Start Claude Code with Chrome integration
claude --chrome

# Then tell Claude:
# "Read the README.md and help me upload cases from [your-file.csv] to ACGME"
```

## Input CSV Format

Your source CSV should have these columns (names are flexible):

| Column | Required | Description |
|--------|----------|-------------|
| Date | Yes | Case date (M/DD/YYYY or MM/DD/YY) |
| Procedure | Yes | Procedure name/description |
| Attending | Yes | Attending physician last name |
| Site | No | Hospital site (if not specified, will be asked) |
| Uploaded? | No | Leave blank for cases to upload, "x" for already uploaded |
| Category | No | Helps with CPT mapping (Epilepsy, Tumor, Hydrocephalus, etc.) |
| Notes | No | Optional comments |

## ACGME Form Fields

Each case requires:

| Field | How It's Set |
|-------|--------------|
| Case ID | Auto-generated: YYMMDDXXXX (date + sequence) |
| Case Date | From CSV Date column |
| Case Year | Set based on your PGY year (e.g., 3) |
| Role | Usually "Lead Resident Surgeon" |
| Site | From CSV or specified (dropdown) |
| Attending | From CSV (dropdown, searchable) |
| Patient Type | Adult or Pediatric (Packard = Pediatric) |
| CPT Code | Mapped from procedure description |

## CPT Code Mappings

### Epilepsy
| Procedure | CPT Code | Category |
|-----------|----------|----------|
| sEEG (stereo EEG) | 61760 | Cranial: Epilepsy |
| VNS (vagus nerve stimulator) | 64568 | Cranial: Epilepsy |
| DBS | 61863 | Cranial: Functional |
| LITT | 61736 | Cranial: Epilepsy |
| IPG Placement/Replacement | 61885 | Peripheral Device Management |
| Craniotomy for FCD/tuber resection | 61510 | Cranial: Epilepsy |
| Hemispherotomy | 61542 | Cranial: Epilepsy |

### Hydrocephalus
| Procedure | CPT Code | Category |
|-----------|----------|----------|
| VPS (new shunt) | 62223 | Pediatric: CSF Diversion |
| Shunt revision | 62180 | Pediatric: CSF Diversion |
| EVD placement | 61210 | Pediatric: CSF Diversion |
| VAD (ventricular access device) | 61210 | Pediatric: CSF Diversion |
| Ommaya reservoir | 61210 | Pediatric: CSF Diversion |

### Spine / Tethered Cord
| Procedure | CPT Code | Category |
|-----------|----------|----------|
| Tethered cord release (TCR) | 63200 | Pediatric: Spinal |
| Myelomeningocele repair | 63704 | Pediatric: Spinal |
| Chiari decompression | 61343 | Pediatric: Spinal |
| Laminectomy/Laminoplasty | 63045 | Spinal |

### Craniosynostosis
| Procedure | CPT Code | Category |
|-----------|----------|----------|
| Suturectomy (endoscopic) | 61550 | Pediatric: Cranial Trauma/Other |
| Suturectomy (open) | 61558 | Pediatric: Cranial Trauma/Other |
| FOA (fronto-orbital advancement) | 61556 | Pediatric: Cranial Trauma/Other |

### Tumor
| Procedure | CPT Code | Category |
|-----------|----------|----------|
| Craniotomy for tumor | 61510 | Pediatric: Cranial Tumor |
| Craniectomy for skull lesion | 61500 | Pediatric: Cranial Tumor |
| EEA (endoscopic endonasal) | 62165 | Cranial: Tumor Sellar |
| Biopsy (stereotactic) | 61750 | Cranial: Tumor |

### Vascular
| Procedure | CPT Code | Category |
|-----------|----------|----------|
| Craniotomy for AVM/cavernoma | 61684 | Cranial: Vascular |
| EC-IC bypass | 61711 | Cranial: Vascular |
| Retrosigmoid craniotomy | 61305 | Pediatric: Cranial Trauma/Other |

### Peripheral Nerve
| Procedure | CPT Code | Category |
|-----------|----------|----------|
| Nerve transfer | 64910 | Peripheral Nerve |
| Nerve repair | 64856 | Peripheral Nerve |

### Other
| Procedure | CPT Code | Category |
|-----------|----------|----------|
| Muscle biopsy | 20200 | Non-Tracked |
| Scalp lesion excision | 61500 | Pediatric: Cranial Tumor |
| Lumbar drain | 62272 | Spinal |
| Lumbar puncture | 62270 | Lumbar Puncture |

## Stanford Sites

| Site Name | Patient Type |
|-----------|--------------|
| Lucile Salter Packard Children's Hospital at Stanford | Pediatric |
| Stanford Health Care | Adult |
| Veterans Affairs Palo Alto Health Care System | Adult |
| Kaiser Permanente Medical Center (Redwood City) | Adult |
| Santa Clara Valley Medical Center | Adult |

## Workflow Details

### Step 1: Prepare CSV
Export your case log to CSV. Mark already-uploaded cases with "x" in the Uploaded column.

### Step 2: Start Claude Code
```bash
claude --chrome
```

### Step 3: Enable Chrome JavaScript
In Chrome: View → Developer → Allow JavaScript from Apple Events

### Step 4: Log into ACGME
Navigate to https://apps.acgme.org/ads/CaseLogs/ and log in.

### Step 5: Run Upload
Tell Claude to read your CSV and upload cases. Example prompt:

```
Read Peds_Cases.csv and upload all cases where the Uploaded column is blank
to the ACGME site. Use Lucile Packard as the site, Lead Resident Surgeon
as the role, Case Year 3, and find the appropriate CPT codes with peds
designation where available.
```

### Step 6: Verify
Check the ACGME site to confirm case count increased.

## Permissions Setup

Add to `.claude/settings.local.json`:
```json
{
  "permissions": {
    "allow": [
      "Bash",
      "Edit",
      "Write"
    ]
  }
}
```

## Chrome Automation Details

The automation uses AppleScript to execute JavaScript in Chrome:
- Finds form fields by ID/class
- Sets dropdown values and triggers change events
- Searches for CPT codes and clicks Add
- Clicks Submit button
- Waits for page to reset before next case

Key form field IDs:
- `ResidentRoles` - Role dropdown
- `Institutions` - Site dropdown
- `Attendings` - Attending dropdown (select2)
- `PatientTypes` - Patient type dropdown
- `CodeDescription` - CPT code search field
- `ProcedureYear` - Case year dropdown

## Troubleshooting

**"JavaScript from Apple Events" error**
→ Enable in Chrome: View → Developer → Allow JavaScript from Apple Events

**Attending not found**
→ Check spelling matches ACGME dropdown exactly (e.g., "Maher" not "Mahar")

**CPT code not found**
→ Search ACGME manually to find correct code, update this README

**Form not submitting**
→ Check all required fields are filled (look for red asterisks)

**Session expired**
→ Log back into ACGME, the automation will continue

## Files in This Project

| File | Description |
|------|-------------|
| `Peds_Cases.csv` | Original source data |
| `Peds_Cases_Final.csv` | Updated with UPLOADED markers |
| `ACGME_Upload_Batch1.csv` | First batch with CPT codes |
| `ACGME_Upload_Batch2.csv` | Second batch with CPT codes |
| `ACGME_Upload_Remaining.csv` | All remaining cases with CPT codes |

## Session History

**January 2026 Upload:**
- Starting count: 288 cases
- Final count: 322 cases
- Total uploaded: 34 cases
- Site: Lucile Salter Packard Children's Hospital
- Role: Lead Resident Surgeon
- Case Year: 3
