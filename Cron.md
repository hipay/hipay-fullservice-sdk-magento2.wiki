# Cron configuration and tasks informations

## Configuration

Several HiPay fullservice features require at least one cron job, which schedules activities to occur in the future.  
A partial list of these activities follows:
- Clean pending orders
- Submit split payment to pay

So, Magento cron:run command must be added to your crontab.

To do that, follow [Magento2 guide](http://devdocs.magento.com/guides/v2.0/config-guide/cli/config-cli-subcommands-cron.html)

## Clean pending orders

Ran every 15 minutes.
If configuration is enabled for any payment methods, this task cancel all orders paid with HiPay Fullservice and are in `Pending` status (API mode) or `Pending Payment` status (HOSTED mode) since more than 30 minutes.

## Pay split payment

Ran one time by day.
For each split payment in pending status, the task send API query to pay each of them.
