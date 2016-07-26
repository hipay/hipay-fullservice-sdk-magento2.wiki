# Platform configuration

Before using the HiPay Fullservice module, the following settings are required and must be configured.
To do so, log in your [HiPay Fullservice back office](https://merchant.hipay-tpp.com).

## Secret passphrase

A secret passphrase is required to allow notifications.  
In the HiPay back office, click on the "_Integration_" tab, then on "_Secret Passphrase_" and enter your passphrase in the "_Data Verification_" section.

[[images/secret_passphrase.png]]

## Allow your servers' IP address(es)

When a request is sent to the HiPay Fullservice servers, the IP address or IP address range from where the connection was made is verified. If it matches with the IP address previously provided by the merchant, the request will be processed. In case of missing or incorrect information, the server will respond with an appropriate error message, indicating the error in the request.

In the HiPay back office, click on the "_Integration_" tab, then on "_Security Settings_" and enter your IP address(es) in the "_IP Restriction_" section.

> **Important!**
>
> When changing your IP addresses, make sure that all the new ones are configured for your account. If not, your server requests will be rejected.

[[images/ip-restriction.png]]

## Configure redirect URLs

To use the HiPay Fullservice module, you **need to configure** the redirect URLs in your HiPay Fullservice back office under "_Integration -> Redirect Pages_".   
Yet,**they are not used** by the HiPay Fullservice module because it sends its URLs.

- Accept Page:    http://notused.com/accept
- Decline Page:   http://notused.com/decline
- Pending Page:   http://notused.com/pending
- Cancel Page:    http://notused.com/cancel
- Exception Page: Empty

Also, check the "_Feedback Parameters_" box and apply changes.

[[images/redirect_pages.png]]

## Configure notification URL

In the HiPay back office, click on the "_Integration_" tab, then on "_Notifications_".

- Notification URL:    http://www.{your-domain.com}/hipay/notify/index
- Request method:      HTTP POST
- I want to be notified for the following transaction statuses: ALL

Don’t forget to replace {your-domain.com} by your own domain.

[[images/notification_url.png]]

### Next step
When you're done with this part, go to the next section: [[Module installation]].
