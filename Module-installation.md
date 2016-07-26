## Module installation

The installation steps are not final.  
For now, the HiPay Fullservice module and SDK are **not packaged in Packagist**.  
Therefore, you need to add two new repositories to your composer.json file and run installation from Composer command line.

### Composer

Enter in your document root directory.

##### Add new repositories  

  + With command line, run:

```
composer config repositories.100 vcs git@github.com:hipay/hipay-fullservice-sdk-magento2.git
composer config repositories.101 vcs git@github.com:hipay/hipay-fullservice-sdk-php.git
```

  + Or edit composer.json and add new repositories:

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

Now you can install the module with command line:
```
composer require hipay/hipay-fullservice-sdk-magento2 dev-master
```
**Note:**  
You can change the branch if you need.  
*E.g.: `composer require hipay/hipay-fullservice-sdk-magento2 dev-develop`*

After composer installation, you must run these command lines:  
`bin/magento module:enable --clear-static-content HiPay_FullserviceMagento`  
`bin/magento setup:upgrade`  
`bin/magento cache:clean`  

If no errors are displayed, the module is installed.  
Go to your Admin area.

# Next step
When you're done with this part, go to the next section: [[Module configuration]].
