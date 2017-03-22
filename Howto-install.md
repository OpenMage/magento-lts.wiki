The suggested way to install this Magento 1 Fork is via composer. For this we know of two working installers with support for the magento core as dependency.

**aydin-hassan/magento-core-composer-installer:**
```
{
    "require": {
        "aydin-hassan/magento-core-composer-installer": "*",
        "openmage/magento-lts": "1.9.3.x-dev"
    },
    "extra": {
        "magento-core-package-type": "magento-source"
    }
}
```

**aoepeople/composer-installers:** 

```
{
    "require": {
        "aoepeople/composer-installers": "*",
        "openmage/magento-lts": "1.9.3.x-dev"
    }
}
```

**Note:** switching to AOEs composer installer will wipe your htdocs folder, it’s not just copying the magento-lts files. If you already symlink local.xml, media and var folder - then just go ahead.