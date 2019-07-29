# 2.1.33

* Made the BrowserOptionHelper public

# 2.1.32

* Made the UCIApp public so you can create your own EasyRepro functions

# 2.1.31

* Removed the unneeded retry from the GetRecordsCommand
* Moved the Form notification step to the UISteps class
* Moved target from seleniumcontext to crmcontext as it isn't Browser only to check targets.
* Fixed an issue where Date only fields were wrongjly converted

# 2.1.30

* Added new step that asserts form notifications. You check the message and type of form notification
* Added additional logging for the WaitForAsyncJobs step

# 2.1.29

* Renamed XPath classes to SeleniumSelector

# 2.1.28

* Fixed issue the usersettings wern't caches over tests resulting in nullreferenceexceptions when using the settings

# 2.1.27

* When navigating to a record, then it will check for alerts. If it is present, it will accept the alert so it can navigate. 

# 2.1.26

* Implemented processing for DateTime fields in multiple timezones. It is assumed the DateTime that is specified in the test is the local time of the current systemuser. When parsing DateTime objects, it will be adjusted to UTC. When sending DateTimes via the User Interface, the datetime is converted to local time of the user.


# 2.1.25

* Implemented DateTime for the userinterface. It uses the DateTime formatting from the user settings to determine the format of DateTime objects to send to the user interface. 