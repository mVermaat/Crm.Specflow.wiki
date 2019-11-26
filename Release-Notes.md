# 2.2.34

* Added wait until a subgrid is available instead of crashed if it isn't finished loading

# 2.2.32

* Replaced a deprecated selenium component

# 2.2.31

* Opportunity close should now throw an error if a business process error appears. Can be supressed by @ExpectedError

# 2.2.28

* Fixed a bug where the read-only flag wasn't asserted propertly due a html change

# 2.2.27

* Screenshots will only be taken if the user is logged in.

# 2.2.26

* Fixed an issue with taking screenshots when the scenario has a : in its name.

# 2.2.25

* Updated EasyRepro - added driverspath to avoid driver path issue
* Fixed an error when trying to expand form notifications that are already expanded

# 2.2.24

* Fixed an issue where trying to open a nonexisting tab resulted in a nullreference. This only happened if the screen was big enough to not have the ... option for more tabs.

# 2.2.22

* Added steps for opportunity close
* Added functionality to use formulas in tables
* Added new step to check ribbon availability

# 2.2.18

* Added new step for form notications on current form

# 2.2.17

* Added a step to close opportunities
* Added the form state 'not on form'

# 2.2.16

* No longer delete records that aren't created by SpecFlow

# 2.2.13

* Added parameter to alias cache addition to set if the added record will be deleted on cleanup (default true)
* Setting retrieve steps to no longer delete aliased records on cleanup

# 2.2.12

* Added a step to assign an alias to a lookup value

# 2.2.11

* Fixed an issue where form loads still didn't always complete correctly
* Added flexibility for project specific evaluations

# 2.2.10

* Added additional options to wait for when calling the WaitForFormLoad

# 2.2.9

* Added double & bigint as number datatypes for setting UI values

# 2.2.8

* Added an option to create your own error messages

# 2.2.7

* Added an option to create your own command bar actions.

# 2.2.6

* When setting DateTime fields, it will no longer use the header instead of the field on the form

# 2.2.5

* Fixed an issue when DateTime fields still had click intercepts
* Fixed an issue where DateTime fields sometimes didn't have the first character set in the field
* Added two additional browser defaults: UCITestMode & StartMaximized are both defaulted to true

# 2.2.2

* Fixed an issue where the click would get intercepted when setting value of a field. This only happened if there was a need to scroll upwards
* Added extra logging during the cleanup step after a test scenario
* A screenshot and a snapshot of the HTML will be taken when a test fails and placed in the TestResults directory.

# 2.2.1

* Added testmode flag in open record
* Update to .NET 4.6.2

# 2.1.46

* Fixed an issue with converting quotes to sales orders.

# 2.1.45

* No longer need to click to open a specific app. Instead the app ID will be retrieved via the API. Reduces errors and improved performance.

# 2.1.44

* Added LastException to CommandProcessor
* Added step to check for error messages
* Adding tag '@ExpectedError' will cause some exceptions to not stop the test

# 2.1.43

* Fixed an issue lookups with special characters didn't get set properly via the UI

# 2.1.42

* AssertHelper.HasProperties will now check for all errors before failing, instead of failing on the first. This method is used in the '{alias} has the following values' step.

# 2.1.41

* Downgraded chromedriver from 76 to 75, because hosted DevOps agents are still on 75

# 2.1.40

* Fixed an issue where the form load got into timeout if the first tab is hidden

# 2.1.39

* Added support for multiline text fields via the UI

# 2.1.38

* Fixed an issue where DateTime and DateOnly fields weren't properly parsed and put into the UI for some formats. Now all formats are parsed properly.

# 2.1.37

* Fixed an issue the HelperMethods refered to the web UI DLL instead of UCI causing forms to fail to load

# 2.1.36

* Added 'AdminConnection' to the connectionmanager class. This connection is the one from the appsettings.config
* Did some minor refactoring

# 2.1.35

* Opening records now require a 'OpenFormOptions' parameter. You can set different options to change the behavior of opening a URL. You can set the ID of the record to open, a parent record and/or a formid. Similar to Xrm.Navigation.OpenForm JavaScript function.

# 2.1.34

* Refactoring for UISteps. Some fields were made readonly
* Refactoring for CommandProcessor. Removed unneeded fields
* Changed Exceptions to TestExecutionExceptions. All these exceptions have a specific error code (int). The error codes can be found in the GlobalTestingContext. You can manually add your own error messages in a BeforeTestRun hook.
* Added a message for unable to login to CRM
* Navigating for records will check for a JavaScript error after the form is loaded and throws an exception if one is found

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