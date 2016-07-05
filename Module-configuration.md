# Module configuration

To start with HiPay Fullservice, you need to set some required configurations:

1. Credentials informations
2. Fraud Emails configuration

Go in your admin area and in the menu select:  
```
Stores => Configuration => Sales[HiPay Fullservice]
```

Here, you need to enter your credentials provided by HiPay.

[[images/fullservice_configuration.png]]


## Credentials

#### HiPay Fullservice credentials configuration.  
It's the main api account. Required By HiPay Fullservice.

|Field|Description|
|-----|-----|
|Api username (production account)|Retrieve it from HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |
|Api password (production account)|Retrieve it from HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |
|Secret passphrase (production account)|Set the same value in HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |
|Api username (test account)|Retrieve it from HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |
|Api password (test account)|Retrieve it from HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |
|Secret passphrase (test account)|Set the same value in HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |

[[images/credentials_conf.png]]

#### HiPay Fullservice credentials Token JS configuration.

Generated in your HiPay BO (Integration => security settings => api credentials public).
Required Hipay Fullservice.

|Field|Description|
|-----|-----|
|Api username (production account)|Retrieve it from HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |
|Api password (production account)|Retrieve it from HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |
|Api username (test account)|Retrieve it from HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |
|Api password (test account)|Retrieve it from HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |

[[images/credentials_js.png]]

#### HiPay Fullservice credentials MO/TO configuration.  
It's the MOT/TO api account and is optional.  
Is only required if you need to pay an order created in Admin area.

|Field|Description|
|-----|-----|
|Api username (production account)|Retrieve it from HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |
|Api password (production account)|Retrieve it from HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |
|Secret passphrase (production account)|Set the same value in HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |
|Api username (test account)|Retrieve it from HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |
|Api password (test account)|Retrieve it from HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |
|Secret passphrase (test account)|Set the same value in HiPay Fullservice back office (https://merchant.hipay-tpp.com) in Integration => Security Settings |

[[images/credentials_moto.png]]

## Template emails

HiPay Fraud detection can be used to send emails to final customers.
They are 3 templates emails:  

*  **Review**: This email is sent to customer, if his payment is in fraud state.
*  **Accept**: This email is sent to customer, if his payment is approved by merchant.
*  **Fraud**: This email is sent to customer, if his payment is denied by merchant.

Each of them are the same configuration:

|Field|Description|
|-----|-----|
|Enabled|Enable/Disable sending|
|Payment Email Sender|Set the sender email|
|Paymen Template|Set the template email. You can **customize it** in your admin magento2. For that, go to *Marketing => Communication[Email templates]* and click on *add new template* then load HiPay email template you want and modify it. |
|Send Payment Email Copy To|Add emails in copy|
|Send Payment Email Copy Method|Select email copy method|

[[images/fraud_email_review.png]]

# Next step
When you're done with this part, go to the next section: [[Payment configuration]].
