# RAMP/RFID SOP Add-On

## Purpose

This SOP add-on explains how to use the RAMP Asset Security Risk Register during device processing.

It should be used alongside the existing RAMP, RFID, repair, and ready-for-sale process.

## When To Use This Check

Use this check when:

- Devices are received
- Devices are moved to repair
- Devices are moved to ready for sale
- Sale labels are being prepared
- Weekly audit checks are being completed

## Key Rule

The order of devices in the Latest Phone Inventory should match:

1. The order in the quote
2. The order in the physical device stack
3. The order in RAMP/RFID records
4. The order used when printing sale labels

This reduces the chance of mixing up devices.

## Received Stage Checks

For each received device, confirm:

- Order number is recorded
- Quote position is recorded
- Device model is recorded
- IMEI is recorded
- RFID is linked
- Physical device matches the record
- Device is in the correct physical area

## Repair Stage Checks

For each repair device, confirm:

- Device is marked for repair
- IMEI is recorded
- RFID is linked
- Repair issue is noted clearly
- Note column includes the IMEI in this format:

```text
R-IMEI

Ready For Sale Checks

For each ready-for-sale device, confirm:

Device has been wiped
Device lock status is confirmed
Device is not iCloud locked
Device is not FRP locked
Device physically matches the listing
Device condition has been checked
IMEI is correct
RFID is correct
Device is in the correct ready-for-sale order
Exception Logging

If an issue is found, record it in AssetRiskRegisterTemplate.csv.

Examples of exceptions:

Missing IMEI
Missing RFID
Duplicate IMEI
Wrong physical stage
Wrong RAMP stage
Missing wipe status
Unknown lock status
Missing R-IMEI repair note
Risk Rating

Use RiskScoringLogic.md to assign the correct risk rating.

Owner Assignment

Assign each issue to the correct owner.

Examples:

Issue	Owner
Missing wipe status	Repair/Admin Team
Missing R-IMEI note	India/RAMP Team
Stage mismatch	Warehouse Team
Duplicate IMEI	Manager/Admin Team
Missing RFID	RFID Operator
Closure

An issue can only be closed when:

The record has been corrected
The physical device has been checked
RAMP/RFID has been updated
The correction has been verified