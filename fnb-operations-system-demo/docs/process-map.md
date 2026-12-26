# Process Map (sanitized)

## GRN to payment
Warehouse GRN email → single-owner POS purchase entry (GRN no. in comment) → automated sheets → invoice register → proof check → PAY/HOLD/PROOF MISSING board → payment batch approval.

Key design choices: one accountable entry owner; GRN number is the join key across every system; proof-missing is a first-class status.

## Sales reporting
POS orders (completed only) → branch-day aggregates ex-VAT for headline, incl-VAT composition → discount/void/channel/daypart splits → daily brief with decisions and follow-up of yesterday's recommendations.
