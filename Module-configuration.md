# Module configuration

Before using the HiPay Fullservice module for Magento 2, the following settings are required and must be configured:

1. Credentials configuration,
2. Fraud e-mails configuration.

In your Magento Admin Panel, select:  
```
Stores => Configuration => Sales [HiPay Fullservice]
```

Then, you need to enter your credentials, provided by HiPay.

[[images/fullservice_configuration.png]]


## Credentials

#### HiPay Fullservice credentials configuration  
The main API account is required to use the HiPay Fullservice module for Magento 2.

|Field|Description|
|-----|-----|
|Api username (production account)|Retrieve it from your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |
|Api password (production account)|Retrieve it from your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |
|Secret passphrase (production account)|Enter the same value as in your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |
|Api username (test account)|Retrieve it from your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |
|Api password (test account)|Retrieve it from your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |
|Secret passphrase (test account)|Enter the same value as in your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |

[[images/credentials_conf.png]]

#### HiPay Fullservice credentials Token JS configuration

Generated in your HiPay Fullservice back office ("Integration" => "Security Settings" => "Api credentials" => "Credentials accessibility": Public).
Required to use the HiPay Fullservice module for Magento 2.

|Field|Description|
|-----|-----|
|Api username (production account)|Retrieve it from your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |
|Api password (production account)|Retrieve it from your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |
|Api username (test account)|Retrieve it from your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |
|Api password (test account)|Retrieve it from your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |

[[images/credentials_js.png]]

#### HiPay Fullservice credentials MO/TO configuration  
The MO/TO API account is optional.  
It is required only if you need to pay an order created in your Magento Admin Panel.

|Field|Description|
|-----|-----|
|Api username (production account)|Retrieve it from your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |
|Api password (production account)|Retrieve it from your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |
|Secret passphrase (production account)|Enter the same value as in your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |
|Api username (test account)|Retrieve it from your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |
|Api password (test account)|Retrieve it from your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |
|Secret passphrase (test account)|Enter the same value as in your HiPay Fullservice back office (https://merchant.hipay-tpp.com) in "Integration" => "Security Settings" |

[[images/credentials_moto.png]]

## Email templates

HiPay Fraud detection can be used to send emails to final customers.
There are 3 email templates:  

*  **Review**: This email is sent to the customer if the payment is in fraud state.
*  **Accept**: This email is sent to the customer if the payment is approved by the merchant.
*  **Fraud**: This email is sent to the customer if the payment is denied by the merchant.

They all have the same configuration:

|Field|Description|
|-----|-----|
|Enabled|Enable/Disable sending|
|Payment Email Sender|Set the sender email|
|Payment Template|Set the email template. You can **customize it** in your Magento 2 Admin Panel. To do so, go to *Marketing => Communications[Email Templates]*, click on *Add New Template*, then load the HiPay email template you want and modify it. |
|Send Payment Email Copy To|Add emails in copy|
|Send Payment Email Copy Method|Select email copy method|

[[images/fraud_email_review.png]]

# Next step
When you're done with this part, go to the next section: [[Payment configuration]].
