## Requirements

The Nosto Magento 2 extension requires at least PHP version 7.0.0. [Nosto's Magento 2 module (version >= 4.0.0)](https://github.com/Nosto/nosto-magento2) module must be also installed before installing this extension.

## Installing the extension

The extension must be installed via [Composer](https://getcomposer.org/) like any other Magento 2 module.

```composer require --no-update nosto/module-nostotagging-cmp:"dev-master" && composer update --no-dev```

After the packages are installed you still need to enable the module by running following commands inside Magento's installation base directory. 

**Note:** Before running the `bin/magento` command make sure the file is executable. 

```shell
bin/magento module:enable --clear-static-content Nosto_Cmp
bin/magento setup:upgrade
bin/magento cache:clean
bin/magento setup:di:compile
```

You might need to change file permissions or ownership of the generated files after the installation.

After running the commands above you can login to the store admin. You will find settings for Category personalization and merchandizing module under Stores > Configuration > Services > Nosto CMP. 