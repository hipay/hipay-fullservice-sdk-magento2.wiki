# Payment methods configuration

In the Magento Admin Portal, select:  
```
Stores => Configuration => Sales[Payment Methods]
```

Here, you can see all the HiPay Fullservice payment methods.

[[images/all_methods.png]]

Before describing the configuration fields for each method, you need to know the difference between *HOSTED* and *API* method types.

## Definitions

#### HOSTED type

A *HOSTED* payment method will redirect your customers to a hosted payment page with a credit card form or will display it in iframe (according to configuration).  
For this method type, PCI compliance is not required.

#### API type

An *API* payment method embeds a credit card form directly on your website.  
For this method type, your website needs to be PCI compliant.

## General configuration

All methods have basic configuration like native magento2 payment methods configuration or general HiPay Fullservice configuration.

|Field|Description|
|-----|----|
|Enabled|Enable/Disable payment method|
|Title|Title display in front|
|Payment Action|Authorization or Sale. See More configuration details below|
|New Order Status|Order Status to set when order is created before payment. *Pending* by default|
|Order status when payment is accepted|Order Status to set to the order when transaction is successful. *Processing* by default|
|Order status when payment is refused|Order Status to set to the order when transaction fails. *On Hold* by default|
|Order status when payment is cancelled|Order Status to set to the order when transaction is cancelled by user. *Canceled* by default|
|Hipay status to validate order|By default, all orders are validated/invoiced during notifications when status *Capture* (118) is sent from HiPay Platform (~10 mns after capture is requested). But you can change this behavior by selecting "Capture Requested" value. In this case, order is validated/invoiced directly on status *Capture Requested* (117)|
|Cancel pending order|Cancel orders stayed in pending because customer not validated payment. More infos in Dev guide [[Cron]] section |
|Payment products|Allowed payment products. Like Visa,Mastercard,Sisal etc...|
|Use 3D Secure|Configure 3D secure behavior. See More configuration details below|
|Rules 3D Secure|Set custom rules to activate or not 3D secure mode|
|Use Oneclick|Enable/Disable Oneclick mode. See More configuration details below|
|Rules Oneclick|Configure Rules to activate or not oneclick mode|
|Payment from Applicable Countries|Limit allowed countries|
|Payment from Specific Countries|Select allowed countries|
|Minimum Order Total| Minimum order total to activate payment method|
|Maximum Order Total| Maximum order total to activate payment method|
|Sort Order|Configure sort order with other payment methods in front|
|Debug|Enable/Disable debug mode (it logs queries).|
|Environment|Stage or Prod. On Stage mode tests api endpoint and your tests credentials are used.|

[[images/general_config_1.png]]

[[images/general_config_2.png]]

## HOSTED type configuration

Specific HOSTED configuration fields.

|Field|Description|
|-----|----|
|Display card selector|Allow to display card selector on hosted page.|
|Custom CSS url|You can customize hosted page with an CSS url. Important, HTTPS protocol is required|
|Template type|Hosted page template style|
|Display hosted page in Iframe|By default, hosted type redirect your customer to an hosted payment page but with iframe mode, this hosted page is displayed in an iframe directly on your website.|
|iFrame Width|Width of the iframe. If iframe mode is enabled.|
|iFrame Height|height of the iframe. If iframe mode is enabled.|
|iFrame Style|*Style* attribute's value of the iframe. If iframe mode is enabled.|
|Wrapper iFrame Style|*Style* attribute's value of the iframe's wrapper. If iframe mode is enabled.|

[[images/hosted_config.png]]

## API type configuration

Specific API configuration fields.

|Field|Description|
|-----|----|
|Display card owner|Display field form for card owner full name|

[[images/api_config.png]]


# More configuration details

## 3D secure activation

You can select between 5 options:  

1. **Disabled**: Bypass 3-D Secure authentication.
2. **Try to enable for all transactions**: 3-D Secure authentication if available.
3. **Force for configured 3ds rules**: 3-D Secure authentication mandatory if rule is valid.
4. **Force for all transactions**: 3-D Secure authentication mandatory.

[[images/3dsecure_options.png]]

Rules configuration have the same process that magento2 price rules.

[[images/3dsecure_rules.png]]

## "Sales" mode (direct capture)

When making a purchase with the "sale" mode, the capture is automatically requested right after authorization. Please refer to the HiPayTPP-GatewayAPI documentation, chapter 3.1 "Request a New Order" (operation).

If the payment fails, the customer is redirected to an error page and the status is defined as "_CANCELED_".

If successful, the customer is redirected to the success page and the status is defined as "_CAPTURE REQUESTED_".

## "Authorization" mode

When making a purchase with the "authorization" mode, the transaction status will be "_AUTHORIZED_" until you ask for the capture. Please refer to the HiPayTPP-GatewayAPI documentation, chapter 3.1 "Request a New Order" (operation).

The customer is not charged directly: you have 7 days to "capture" this order and charge the customer. Otherwise, the order is cancelled.

If the authorization fails, the customer is redirected to an error page and the status is defined as "_CANCELED_".

If the authorization is successful, the customer is redirected to the success page and the status is defined as "_AUTHORIZED_".

To capture the transaction, see [[Manual capture and refund]]

## One-Click (only available for credit card payment methods)

If the One-Click option is enabled, your system will create an "alias" for the credit card. Customers will thus be able to use a saved credit card for their second transaction and won't need to fill in all the payment data again.

[[images/front_oneclick_selected.png]]

[[images/front_oneclick_not_selected.png]]

Customer can delete them from his account.  

[[images/customer_ccards.png]]

# Next step
When you're done with installation/configuration part, you can begin to use the module.  
Learn more: [[Manual capture and refund]], [[Split Payment]]
