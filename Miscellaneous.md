# Miscellaneous

## Logger

The HiPay Fullservice module does not include a custom logger.
It uses preference for \Psr\Log\LoggerInterface

## Plugin

The HiPay Fullservice module uses a *plugin*.

It is executed **around** the `execute` method of the [CaptureCommand](https://github.com/magento/magento2/blob/develop/app/code/Magento/Sales/Model/Order/Payment/State/CaptureCommand.php#L22) class.  
It is used to set custom state, status and history when the capture command is used.

If order's payment method is one of HiPay so we execute only our method else we proceed original method.
