# Risk Scoring Logic

## Purpose

This document defines how risk ratings are assigned in the RAMP Asset Security Risk Register.

Each exception is rated based on the potential impact to Mobile Guru.

## Risk Rating Levels

| Risk Rating | Meaning |
|---|---|
| Low | Minor data quality issue with limited business impact |
| Medium | Process issue that could cause delay, confusion, or incorrect repair handling |
| High | Security, sales, or asset tracking issue that requires urgent correction |
| Critical | Severe issue that may involve customer data, lost assets, or major control failure |

## Exception Rules

| Exception | Risk Rating | Reason |
|---|---|---|
| Device marked ready for sale but wipe status missing | High | Device may contain previous user data |
| Device marked ready for sale but lock status unknown | High | Device may be iCloud locked, FRP locked, or not sellable |
| Duplicate IMEI found | High | Creates asset tracking and sale accuracy risk |
| Device stage in RAMP does not match physical location | High | Device may be misplaced or incorrectly processed |
| Repair device missing R-IMEI note | Medium | Repair import into RAMP may fail or be incorrect |
| Device in repair for more than 14 days | Medium | Device may be stuck without follow-up |
| Missing RFID | Medium | Device tracking is incomplete |
| Missing IMEI | High | Device cannot be reliably identified |
| Missing order number | Medium | Device cannot be traced back properly |
| Missing device model | Low | Minor record quality issue, unless linked to sale error |
| Sold device still showing active in RAMP | Critical | Major inventory and control failure |
| Customer device missing or unaccounted for | Critical | Potential customer data and asset loss issue |

## Risk Treatment

| Risk Rating | Required Action |
|---|---|
| Low | Correct during normal review |
| Medium | Assign owner and fix within 3 business days |
| High | Escalate and fix within 1 business day |
| Critical | Escalate immediately to management |

## Status Values

Use the following status values:

- Open
- In Progress
- Closed
- Escalated