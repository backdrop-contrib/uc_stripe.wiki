# `uc_recurring` has not yet been ported to Backdrop, but if/when it is, these notes will be useful.

`uc_stripe` uses the `uc_recurring` module for recurring payments. It is also equipped 
to handle recurring payments that require authentication (See the `uc_recurring` 
steps below).

## Recurring Payments Setup

You'll need the Ubercart Recurring (`uc_recurring`) module installed. It is not
listed as a dependency for this Stripe payment module because
this module can be used without recurring payments, but it is a dependency to use the recurring payments piece of
this module. Note that this module does *not* use Stripe subscriptions.
Instead, recurring payments are managed by `uc_recurring`, which does not
retain any valid CC info, only the stripe customer id.

Recurring payments require automatically triggered renewals using
`uc_recurring_trigger_renewals` ("Enabled triggered renewals" must be enabled
on **admin/store/settings/payment/edit/recurring**)

You should also set your email message for recurring payments that require
Authentication. The system will email your customers with a link so that they
can authenticate and have their payment processed.
(You can edit from here: **admin/store/settings/payment/edit/gateways**)