# Split payments

## How it's work

When an order is created with a HiPay Fullservice split payment method, n split payment are created.
N depending to selected payment profile.

A split order is validate when payment is captured.
At this moment, n split payment for this order is recorded.
The order is fully invoiced (but not fully captured in HiPay platform) and you can prepare shipment.

The first split payment is always debited at the payment date in capture mode or when you capture manually in Authorization mode.

Then, with a [[Cron]] task, each of split is debited at his relative date to pay.

## Split payment methods

HiPay Fullservice module include a split payment methods.  
They are two payment methods available:

* HiPay Fullservice Hosted Page Split Payment
* HiPay Fullservice Credit Card Split Payment

Each of them is based on **HOSTED** mode or **API** mode.  

But before to use them, you need to create payment profiles.

## Payment profiles

A payment profile define how the payment is split.

Go to `Sales => [HiPay Fullservice]Payment Profiles`.

[[images/payment_profiles_list.png]]

Click on button *Create New Payment Profile*.

Fill the form with:

* *Name*: Public name for your payment profiles
* *Period Unit*: Unit for billing during the subscription period.
* *Billing Frequency*: Number of billing periods that make up one billing cycle.
* *Maximum Billing Cycles*: Number of billing cycles for payment period.

Eg. If you want to divide the amount in 3 with 1 billing by month:
* Period Unit: `month`
* Billing Frequency: `1`
* Maximum Billing Cycles: `3`

and save it.

[[images/new_payment_profile.png]]

### Split payment method configuration

Once you have a payment profile at least, you can configure a split payment method.

For general configuration refer to [[Payment-configuration]].

Specific configuration:

|Field|Description|
|-----|----|
|Split Payment Profile|Select active split payments profiles. They will appear in front and customer can choose one of them.|

[[images/split_payment_config.png]]

### Split payment view

You can consult split payment list in `Sales => [HiPay Fullservice]Split Payment`

For each split, you can edit,delete or pay it immediately.  
In edition, you can change date to pay or the amount to pay.

**Be careful, if you don't know what you do, don't do it.**

[[images/split_payment_list.png]]

[[images/split_payment_edit.png]]
