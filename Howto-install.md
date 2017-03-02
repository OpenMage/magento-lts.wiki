**Question:** I used to work with firegento/magento package and I need to give openmage/magento-lts a try to test some fixes. Since you'are not using "type": "magento-core", with which composer installer I can install it.

Every time I download the package inside vendor but it was never deployed in src/ folder, any thought?

**Answer:**
```
{
    "require": {
        "aoepeople/composer-installers": "*",
        "openmage/magento-lts": "1.9.3.1-dev"
    }
}
```

**Note:** switching to AOEs composer installer will wipe your htdocs folder, it's not just copying the magneto-lts files into. If you already symlink local.xml, media and var folder - then just go ahead.