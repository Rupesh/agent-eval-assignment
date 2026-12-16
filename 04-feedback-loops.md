# Step 4: Analyze and Improve (Feedback Loops)

Trace three invented failure scenarios end to end. Use the cause tags from `extensions/four-causes-diagnosis.md`.

## Template (copy per scenario)

### Failure scenario N: <short title>
- **What happened:**
- **Detected by:** (offline test / online monitor / user feedback / human review)
- **Diagnosis:** dominant cause (M/F/E/Fi) and contributing causes
- **Fix type:** runtime adaptation / architecture redevelopment / model change / requirement change
- **Fix description:**
- **Risk of the fix** (e.g. runtime changes destabilizing behavior):
- **New or updated test case(s) added:** TC-__
- **Safety case update (if any):**

## Scenario 1
## Scenario 2
## Scenario 3

## Runtime vs redevelopment: my decision rule
When should an issue be handled by online adaptation versus offline redevelopment?
