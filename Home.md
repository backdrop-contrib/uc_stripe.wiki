Welcome to the uc_stripe wiki!

**NOTES**:
1. The `uc_credit` setting "Validate credit card numbers at checkout" must be
disabled on admin/store/settings/payment/method/credit - `uc_credit` never sees
the credit card number, so cannot properly validate it (and we don't want it to
ever know the credit card number.)

2. `uc_stripe` creates it's own payment pane. Ensure the correct ordering by visiting
*Store > Configuration > Checkout* (**admin/store/settings/checkout**).