# Overview
This wiki is to describe the state of test automation in Firefox for iOS.

# Current Status
In master branch, every check in is verified with unit test suite upon merge. It is also enabled by default on Buddybuild when a build is triggered via a PR request.  However, UI/XCUI tests are scheduled to execute on master branch, and on release branches, once per day due to its size.  It takes about 2 hours to complete on buddybuild.

The tests are listed in XCode under the Test navigator tab. Tests that are not enabled for the selected scheme would be greyed out.

# Schemes
Currently, there are four schemes executed on BuddyBuild for running the tests. They run on a daily basis on master and the production branch thanks to a scheduled build:
* Fennec_Enterprise_UITests scheme for UI Testing.
* Fennec_Enterprise_XCUITest scheme for XCUITesting. This scheme runs around 170-190 tests. It runs once for iPhone and once for iPad every day. 
* Fennec_Enterprise_SmokeXCUITest. This scheme has a set of tests that runs daily as part of a bigger Smoketest suite where the rest of the tests can't be automated.
* Fennec_Enterprise_XCUITests_Integration. This schema runs for every PR thanks to an environment set with Jenkins. It only runs a few tests which involve Firefox-iOS and Nightly Desktop. The aim of this is to test that the Sync works between platforms, that's why its name.

These schemes can be also used locally to execute tests on simulators. Fennec_Enterprise_UITests scheme has additional libraries (Namely, KIFTest and EarlGrey) which are required to run tests in UITests package.  For Fennec_Enterprise_XCUITests schemes MappaMundi library is required.

If you would like to run UITests on Buddybuild for your PR, please change your PR's scheme to Fennec_Enterprise_UITests scheme. (Click the cogwheel icon next to the title of your PR)  But be prepared to wait for next 2 hours. And same for XCUITests.

## Running on Device
Because Fennec_Enterprise_UITests scheme requires a separate license, XCode will complain if one tries to run the test on the actual device.  One workaround is to enable UITests/XCUITests in Fennec scheme, as it does not require the enterprise provisioning profile in the Client setting.  However, to run UITests, one must include additional parameters in the Test section of the scheme.
* On 'Arguments Passed On Launch', add 'FIREFOX_CLEAR_PROFILE' and 'FIREFOX_TEST'
* On 'Environmental Variables', add 'DYLD_INSERT_LIBRARIES' : @executable_path/EarlGrey.framework/EarlGrey

# UITests
Tests under UITests package are considered as 'grey-box' tests, where tests can inject specific configuration or values into the target app prior to testing.  It uses a mix of KIFTest and EarlGrey. 
* KIFTest link: https://github.com/kif-framework/KIF
* Earl Grey link: https://github.com/google/EarlGrey
**If you need to modify the app's settings in order to run tests, then you'll need to write UITest**

Initially, KIFTest was used, but Earl Grey was used later to cover the areas where KIF failed on timing/element detection.  

One downside of UITests is that the app does not reset between tests - the same instance of Firefox iOS is used for the entire duration of the test execution. So each test has their own setup/cleanup method.  So far it appears there is no easy way to reset the app between tests, because this would make the running db to lose connection, and cause failures. Any solution to this issue will be welcomed.

One another thing is that because the tests technically execute as unit tests, one cannot pause the execution and manipulate the UI of the app.  The UI will be frozen, and it will interact only when the test is running.

# XCUITests
Tests under this package are considered complete black-box tests, with no visibility to the innards of the Firefox iOS app state. This is also the test suite that takes most time, with slightly over an hour of execution time. There are many helpful websites on writing XCUITests, like [this one](http://masilotti.com/ui-testing-cheat-sheet/).
**If you need to write a black-box UI test, then you'll need to write XCUITests**

One downside of XCUITests is that it appears the SimplePageServer (to prop up mock websites) does not start properly when the XCUITest script calls them. The workaround for this has been the use of `GCDWebServers`. Thanks to that is possible to use testing websites. There are [several examples](https://github.com/mozilla-mobile/firefox-ios/blob/master/XCUITests/WebPagesForTesting.swift) already implemented. A quick how to use it would be:
* Create your testing website in the correct folder, [test-fixtures](https://github.com/mozilla-mobile/firefox-ios/tree/master/test-fixtures) folder
* Add the test name where the [server](https://github.com/mozilla-mobile/firefox-ios/blob/master/XCUITests/WebPagesForTesting.swift) is implemented
* Open your website as a regular one: `navigator.openURL(path(forTestPage: "testing-page.html"))` or `navigator.openNewURL(urlString: path(forTestPage: "testing-page.html"))`

When launching these tests the app will start from a clean state, like a fresh install everytime. There are some ways to change this behaviour in order to have data pre-loaded or to start from a different initial state:

### Pre-loaded data
So far, prepopulating the History and Bookmarks is possible by loading the Browser DB created while browsing into the app. This DB is created and stored in real devices or simulators and can be found in a similar path:

``` ~/Library/Developer/CoreSimulator/Devices/<DeviceID>/data/Containers/Shared/AppGroup/<AppGroupID>/profile.profile/browser.db```

Then the DB file has to be copied to the [test-fixtures](https://github.com/mozilla-mobile/firefox-ios/tree/master/test-fixtures) folder. Now it could be used by any existing or new XCUITest:

```
   func testWithPrepopulatedDB() {
        let file = "NameYourDB-browser.db"
        let arg = LaunchArguments.LoadDatabasePrefix + file
        app.terminate()
        restart(app, args: [LaunchArguments.SkipIntro, LaunchArguments.SkipWhatsNew, arg])
        // Now there will be items in the History and/or Bookmarks
        ...
   }
```
The ability to store and access the generated DB could be very useful for future tests and different tests scenarios. For example, it is possible to create a script which runs different tests and manages the DB so that it can be used for others. Please see [video example here](https://youtu.be/OKsdn5tkMec)
  1. TestA is launched. It creates a browser DB.
  2. DB is saved and stored correctly.
  3. TestB is launched. It uses the previous created DB.

From here many more options are available for testing.

Further work to be able to get different prepopulated data, like Logins DB is [ongoing](https://bugzilla.mozilla.org/show_bug.cgi?id=1438110)

### Change initial state
In order to be able to change the initial state of the app is possible to use arguments when launching the app. There are already some defined [here](https://github.com/mozilla-mobile/firefox-ios/blob/master/Shared/LaunchArguments.swift).
Using these arguments allows us to, for example, skip the intro or clear profile. Check how the defined ones [work](https://github.com/mozilla-mobile/firefox-ios/blob/master/Client/Application/TestAppDelegate.swift). In addition to those, more arguments can be added for example to start the app with a different setting by default, using one of the already defined [PrefsKeys](https://github.com/mozilla-mobile/firefox-ios/blob/9e0c46607a5f6c24f64fc59d01dd9742e0c3419e/Shared/Prefs.swift) or adding a new one.  

## FxScreengraph
This deserves a [separate wiki page](https://github.com/mozilla-mobile/firefox-ios/wiki/FxScreenGraph-and-XCUITest).  It is strongly recommended to use FxScreenGraph when writing a XCUITest.

# Status
The UI/XCUI Test automation status is being updated here: https://github.com/mozilla-mobile/firefox-ios/projects/2.  You are welcome to take one from our to-do lists and make contributions.

## Criteria for Automation. Best Practices
In order to create new tests these are good practices to follow:
- Have a clear goal of the test
- Make it simply, breaking it into clear steps
- The best approach would be to create one test for one major task

## What to automate
- Common scenarios. Do not try to create tests for edge cases
- Basic scenarios with as simple as possible scripts
- Try to minimize the external dependencies
- Short tests are more likely to be stable
- General cases, if tests only apply for one device has to be clearly specified

# Questions
Please send questions to irios@mozilla.com or ping :irios in mozilla slack.
