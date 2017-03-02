**Question:** I used to work with the firegento/magento package and I want to give openmage/magento-lts a try to test some fixes. Since you're not using "magento-core" composer package type, which composer installer do I need to use?

**Answer:**
```
{
    "require": {
        "aoepeople/composer-installers": "*",
        "openmage/magento-lts": "1.9.3.1-dev"
    }
}
```

**Note:** switching to AOEs composer installer will wipe your htdocs folder, it's not just copying the magneto-lts files. If you already symlink local.xml, media and var folder - then just go ahead.