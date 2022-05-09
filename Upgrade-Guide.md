Use this page if you need to upgrade from 1 version from this framework to another. If you need to upgrade across multiple versions, you need to perform these upgrades in sequence. 

# 3.2 to 3.3

* If you use a non-english base language or have the languagecode property in the app.config not in english, you need to setup [localization](https://github.com/DynamicHands/Crm.Specflow/wiki/Writing-Features#localization)
* In the GlobalTestingContext the Property 'ButtonTexts' has been renamed to 'LocalizedTexts'. See [here](https://github.com/DynamicHands/Crm.Specflow/wiki/Writing-Features#localization) for the documentation regarding how to configure it. You can find the keys for the old properties that used to be in the ButtonText class in the Constants.LocalizedTexts class.