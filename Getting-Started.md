# Setting up the SpecFlow project

For installation of SpecFlow and basic setup, please read [this](https://specflow.org/getting-started/)

# Default.srprofile

An additional setup step is setting the correct Targets and Transformation in the Default.srprofile. I recommend copy pasting the whole file from the [sample project](https://github.com/mVermaat/Crm.Specflow/blob/master/Vermaat.Crm.Specflow.Sample/Default.srprofile). The only element you should keep from your original file is the 'Settings' element with the projectname and projectid. You also need to manually add any additional assemblies in case you have your own assemblies for steps.

# App.config

For the app.config I recommend copy pasting the appsettings section from the [sample project](https://github.com/mVermaat/Crm.Specflow/blob/master/Vermaat.Crm.Specflow.Sample/app.config) into your app.config.

# DefaultData.xml

This file need to exist for the test to run. You can copy paste it from the [sample project](https://github.com/mVermaat/Crm.Specflow/blob/master/Vermaat.Crm.Specflow.Sample/DefaultData.xml) and add your own data. The file can be empty. Also don't forget to set it to 'copy always' in the file's properties.