# Split payments

## How it works

When an order is created with a HiPay Fullservice split payment method, n split payments are created (n depending on the selected payment profile).

A split order is validated when payment is captured.
Upon payment capture, n split payments are recorded for this order.
The order is fully invoiced (but not fully captured in the HiPay platform) and you can get ready for shipment.

The first split payment is always debited on the payment date in Capture mode or when you capture manually in Authorization mode.

Then, with a [[Cron]] task, each split payment is debited on its respective payment date.

## Split payment methods

The HiPay Fullservice module includes two payment methods available for split payment:

* HiPay Fullservice Hosted Page Split Payment,
* HiPay Fullservice Credit Card Split Payment,

based on the **HOSTED** or **API** mode.  

Before using them, you need to create payment profiles.

## Payment profiles

A payment profile defines how the payment is split.

Go to `Sales => [HiPay Fullservice]Payment Profiles`.

[[images/payment_profiles_list.png]]

Click on *Create New Payment Profile*.

Fill in the form:

* *Name*: Public name for your payment profile
* *Period Unit*: Unit for billing during the subscription period
* *Billing Frequency*: Number of billing periods that make up one billing cycle
* *Maximum Billing Cycles*: Number of billing cycles for the payment period

E.g.: If you want to split the amount in 3 installments with 1 billing per month:
* Period Unit: `month`
* Billing Frequency: `1`
* Maximum Billing Cycles: `3`

Don't forget to save the information.

[[images/new_payment_profile.png]]

### Split payment method configuration

Once you have at least one payment profile, you can configure a split payment method.

For general configuration, please refer to [[Payment-configuration]].

Specific configuration:

|Field|Description|
|-----|----|
|Split Payment Profile|Select active split payments profiles. They will appear in front and customer can choose one of them.|

[[images/split_payment_config.png]]

### Split payment view

A split payment overview is available in `Sales => [HiPay Fullservice]Split Payment`.

For each installment, you can edit, delete or pay it immediately.  
You can also change the payment date or the amount to pay.

**Be careful: if you don't know what to do, don't do it.**

[[images/split_payment_list.png]]

[[images/split_payment_edit.png]]
