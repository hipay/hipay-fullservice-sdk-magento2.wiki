# Platform configuration

Before using HiPay Fullservice module, you need to configure required informations.
To configure all following settings you must log in your [HiPay Fullservice back office](https://merchant.hipay-tpp.com);

## Secret passphrase

A secret passphrase is required to allow notifications.  
On HiPay BO, click on the "_Integration_" tab, then on "_Secret Passphrase_" and enter your passphrase in the "_Data Verification_" section.

[[images/secret_passphrase.png]]

## Allow the IP addresses of your servers

When a request is sent to the HiPay Fullservice servers, the IP address or IP address range from where the connection was made is verified. If it matches with the IP address previously provided by the merchant, the request will be processed. In case of missing or incorrect information, the server will respond with an appropriate error message, indicating the error in the request.

On HiPay BO, click on the "_Integration_" tab, then on "_Security Settings_" and enter your IP address(es) in the "_IP Restriction_" section.

> **Important!**
>
> When changing your IP addresses, make sure that all the new ones are configured for your account. If not, your server requests will be rejected.

[[images/ip-restriction.png]]

## Configure redirect URLs

To use the HiPay Fullservice module, you **need to enter** the redirect URLs in your HiPay Fullservice back office under "_Integration -> Redirect Pages_".   
But **they are not used** by HiPay Fullservice module because it send its urls.

- Accept Page:    http://notused.com/accept
- Decline Page:   http://notused.com/decline
- Pending Page:   http://notused.com/pending
- Cancel Page:    http://notused.com/cancel
- Exception Page: Empty

Also, check the "_Feedback Parameters_" box and apply the changes.

[[images/redirect_pages.png]]

## Configure notification url

On HiPay BO, click on the "_Integration_" tab, then on "_Notifications_"

- Notification URL:    http://www.{your-domain.com}/hipay/notify/index
- Request method:      HTTP POST
- I want to be notified for the following transaction statuses: ALL

Don’t forget to replace {your-domain.com} by your own domain.

[[images/notification_url.png]]

### Next step
When you're done with this part, go to the next section: [[Module installation]].
