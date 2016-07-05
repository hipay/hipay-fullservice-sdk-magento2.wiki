# Miscellaneous

## Logger

HiPay Fullservice Module do not include a custom logger.
It use preference for \Psr\Log\LoggerInterface

## Plugin

A *Plugin* is used in HiPay Fullservice Module.

It's executed **around** `execute` method of [CaptureCommand](https://github.com/magento/magento2/blob/develop/app/code/Magento/Sales/Model/Order/Payment/State/CaptureCommand.php#L22) class.  
It's used to set custom state,status and history when capture command is used.

If order's payment method is one of HiPay so we execute only our method else we proceed original method.
