After installing the module, there are a few more steps and checks to be done in order to enable it.

## Warning

Full page cache will be disabled automatically for all category pages.


## Check the tokens

The APPS token should be present to enable the usage of category merchandising. If it missing please reconnect the account by navigating to `Marketing -> Nosto -> Nosto Dashboard -> Settings` and press on Reconnect. 


## Enable category merchandising

Navigate to `Stores -> Settings -> Configuration -> Service -> Nosto Category Merchandising`  and select `Yes` in the dropdown

![image](https://user-images.githubusercontent.com/44775916/67565086-3c5fa180-f72d-11e9-8df9-e1fcbed63ebb.png)

Clear the cache. After that the `Relevance` should appear in the category page.

![image](https://user-images.githubusercontent.com/44775916/72806640-3f9bf800-3c5e-11ea-8e6a-7c1a58cea672.png)


## Translation

For translating the dropdown text please follow the Magento 2 [documentation](https://devdocs.magento.com/guides/v2.3/config-guide/cli/config-cli-subcommands-i18n.html)


## Product attributes

 In order for faceting to be correct, all product attributes that are used for filtering should be added to the product tags and synchronised to Nosto 