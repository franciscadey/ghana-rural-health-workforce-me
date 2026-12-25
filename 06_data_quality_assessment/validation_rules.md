# Workforce Data Validation Rules

These rules are proposed controls for the hypothetical workforce reporting system. Flags should trigger review; they should not automatically assume which source is correct.

| Rule ID | Validation condition | Error message or flag | Corrective action | Responsible officer |
|---|---|---|---|---|
| VR001 | Every doctor record must contain a valid permanent unique staff ID. | Missing or invalid staff ID. | Verify identity and appointment documentation; assign or correct the approved ID. | Facility HR/records officer |
| VR002 | A staff ID must not have duplicate active assignment records for the same facility and overlapping dates unless a documented reason exists. | Potential duplicate assignment. | Check source records and retain only verified assignment entries; preserve audit history. | Facility HR/records officer |
| VR003 | District report, facility register and central payroll doctor counts must be compared for the same period; any difference must be flagged, not forced to match. | Workforce count discrepancy across sources. | Verify individual records, document reasons and reconcile totals. | Facility HR, District M&E Officer; Regional M&E oversight |
| VR004 | Study leave must have approved status, start date and expected/actual end date; dates must be logically valid. | Missing or invalid study-leave dates/status. | Verify approval and update leave record. | Facility HR officer |
| VR005 | Every expected facility report must be accounted for in the reporting cycle. | Missing facility report. | Follow up, retrieve report or document approved exception. | District M&E Officer / district records officer |
| VR006 | Report submission date must be on or before the configured reporting deadline, or a late submission reason must be recorded. | Late or pending report. | Follow up and record submission date and reason for delay. | District M&E Officer |
| VR007 | Transfer records must include effective date, previous station and new station; assignment dates must not overlap inconsistently. | Incomplete or conflicting transfer details. | Verify transfer approval and update assignment history. | Facility HR and district records officer |
| VR008 | Annual leave duration must be within approved entitlement or carry an authorised exception. | Leave duration exceeds entitlement or lacks approval. | Verify leave approval and correct dates/status. | Facility HR officer |

## Coverage by data quality dimension
- Uniqueness: VR001, VR002
- Consistency: VR003, VR007
- Validity: VR004, VR007, VR008
- Completeness: VR001, VR004, VR005, VR007
- Timeliness: VR006
- Accuracy: VR003 and documentary verification across the rules

## Implementation note
Automated rules should generate flags and audit logs. Exceptions should be reviewed by authorised staff; a system flag alone does not establish that a record is wrong.
