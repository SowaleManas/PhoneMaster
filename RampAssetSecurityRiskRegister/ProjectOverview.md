# RAMP Asset Security Risk Register

## Project Purpose

This project creates a security and operational risk register for devices moving through the RAMP/RFID lifecycle at Mobile Guru.

The register is designed to identify issues such as:

- Missing IMEI
- Missing RFID
- Duplicate IMEI
- Device stage mismatch
- Missing wipe evidence
- Unknown lock status
- Incorrect repair notes
- Devices stuck in repair for too long

## Business Problem

Mobile Guru handles refurbished phones across multiple stages, including received, repair, and ready-for-sale.

If device records are inaccurate, there is a risk of:

- Selling a locked device
- Selling an unwiped device
- Losing track of inventory
- Incorrect repair processing
- Duplicate or incorrect IMEI records
- Poor audit evidence

## Project Objective

The objective is to create a lightweight asset security risk register that tracks device exceptions and assigns risk ratings.

## Scope

This project covers:

- RAMP asset stage checks
- RFID matching
- IMEI validation
- Repair note checks
- Wipe status checks
- Lock status checks
- Ready-for-sale validation
- Exception reporting

## Out of Scope

This project does not include:

- Full SIEM implementation
- Automated API integrations
- Customer data extraction
- Network monitoring
- Penetration testing

## Deliverables

The deliverables for this project are:

1. Asset risk register template
2. Exception dashboard template
3. Risk scoring logic
4. Weekly report template
5. RAMP/RFID SOP add-on
6. Sample test data

## Expected Business Value

This project improves:

- Asset tracking accuracy
- Security control over refurbished devices
- Repair process quality
- Sale readiness validation
- Management reporting
- Audit evidence