## Module installation

For now, the HiPay Fullservice module for Magento 2 is **not packaged in Packagist**.  
Therefore, you need to add two new repositories to your composer.json file and run the installation with the Composer command line.

### Composer

Go to your document root directory.

##### Add new repositories  

  + Run the following command line:

```
composer config repositories.100 vcs git@github.com:hipay/hipay-fullservice-sdk-magento2.git
composer config repositories.101 vcs git@github.com:hipay/hipay-fullservice-sdk-php.git
```

  + Or edit the composer.json file and add new repositories:

```
"repositories": {
        ...,

        "100": {
            "type": "vcs",
            "url": "git@github.com:hipay/hipay-fullservice-sdk-php.git"
        },
        "101": {
            "type": "vcs",
            "url": "git@github.com:hipay/hipay-fullservice-sdk-magento2.git"
        }
    }

```
##### Module installation

You can now install the module with the following command line:
```
composer require hipay/hipay-fullservice-sdk-magento2 dev-master
```
**Note:**  
You can change the version if you need.  
*E.g.: `composer require hipay/hipay-fullservice-sdk-magento2 dev-develop`*

After the Composer installation, you must run these command lines:  
`bin/magento module:enable --clear-static-content HiPay_FullserviceMagento`  
`bin/magento setup:upgrade`  
`bin/magento cache:clean`  

If no errors are displayed, the module is installed.  
You can then go to your Magento Admin Panel.

# Next step
When you're done with this part, go to the next section: [[Module configuration]].
