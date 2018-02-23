
# Python Selenium and Appium automation framework

* **Introduction**
* **Installation**
* **Repository details**
* **Example**
* **Usage**
* **Utilities**

***
**Introduction**

A Pythonic GUI and API test automation framework to write Selenium, Appium and API tests in Python using the Page Object pattern. It comes with many useful third-party integrations like CircleCI, Jenkins, Slack, Email, TestRail, pytest, Browserstack, Saucelabs etc., and helps you get started with QA automation of mobile(Android and iOS) and web applications quickly. This repository is developed and maintained by Qxf2 Services (https://qxf2.com). 

This document provides step by step guide on components of our framework and provides good usage examples which help you get setup with Qxf2 automation framework quickly. This framework is startup-friendly and suitable for early-stage products automation.

***
**Installation**

a) Install Python 2.x

b) Add Python 2.x to your PATH environment variable

c) If you do not have it already, get pip (NOTE: Most recent Python distributions come with pip)

d) pip install -r requirements.txt to install dependencies

e) Get set up with your browser driver. If you don't know how to, please try:

* For Chrome: https://sites.google.com/a/chromium.org/chromedriver/getting-started

* For Firefox: https://developer.mozilla.org/en-US/docs/Mozilla/QA/Marionette/WebDriver	#Note: Check firefox version & selenium version compatibility before downloading geckodriver.

f) [ADVANCED and OPTIONAL] Update 'conf/remote_credentials.py' if you want to run on BrowserStack/Sauce Labs

g) [ADVANCED and OPTIONAL] In case you have TestRail Integration update the 'conf/testrail.conf' with proper case ids. Also update the 'conf/testrail.env' with url,user,password.

h) [ADVANCED and OPTIONAL] Refer 'utils/post_test_reports_to_slack.py'and add slack incoming webhook url if you want to post the test reports on Slack channel.

If your setup goes well, you should be able to run a simple test with this command:

* Chrome: python tests/test_example_form.py -B Chrome

* Firefox: python tests/test_example_form.py -B Firefox

***

**Repository details - Directory structure of our current Templates**

./

a) conf: For all configurations and credential files

b) log: Log files for all tests

c) page_objects: Contains our Base Page, different Page Objects, DriverFactory, PageFactory

d) endpoints: Contains our Base Mechanize, different End Points, API Player, API Interface

e) app: Contains mobile APK file

f) screenshots: For screenshots

g) tests: Put your tests here

h) utils: All utility modules (email_util,TestRail, ssh_util, BrowserStack, Base Logger, post_test_reports_to_slack) are kept in this folder

***

a) **conf** -  All the configurations and credential files are maintained in the .conf file. Each parameter in the conf file is stored as key/value pair. In our framework, we are using conf files for fetching these data values. For example, the details like name, email, phone, and gender are stored in a conf file as shown below.

<pre lang='python'>
example_conf.py

name = "name"
email = "email"
phone_no = phone_no
gender = "gender"</pre>

The same details can be fetched from the example_conf.py file using the below code in the test script.

<pre lang='python'>
import conf.example_form as conf
        name = conf.name
        email = conf.email
        phone = conf.phone_no
        gender = conf.gender</pre>

b) **log** - While running a test, we may need some information to be logged in the console and a log file. Information could be any detail depending on our need. This information helps us to understand the test steps and any failure/success of the test execution. We have a class called Base_Logging() which wraps around Python's logging module and takes care of logging functionality.

c) **page_objects** - Our framework is implemented in one of the popular model known as Page object pattern. It allows writing robust automation scripts that are maintainable. Page objects are the objects that represent a webpage. It encapsulates the locators and actions which can be performed on any page. The Page object pattern makes it easy and quick to modify tests to suit corresponding changes in the application's UI. The test will interact with the methods defined in these pages. If the webpage changes, fix needs to be done in one place only. You need to create a Page object for each page of your application or different pages for the different functions you want to implement.

In the Repository, we have two web pages namely -
<ul>
 	<li><a href="https://qxf2.com/selenium-tutorial-main">selenium-tutorial-main</a></li>
 	<li><a href="https://qxf2.com/selenium-tutorial-redirect">selenium-tutorial-redirect</a></li>
</ul>

We have sample tests in the repository that would fill the form in the selenium-tutorial-main page and get redirected to the selenium-tutorial-redirect page when the form is submitted. We have implemented this by defining all the objects and actions in separate pages. The DOM elements in the selenium-tutorial-main page/selenium-tutorial-redirect page and the actions performed on the objects are included in the tutorial_main_page.py/tutorial_redirect_page.py respectively. If there are any changes made to elements in the selenium-tutorial-main page, by simply updating the script in that particular page object file the developer should be able to run the automation tests. For example, In our Selenium tutorial main web page consists of a header, footer, form and table objects in which header and footer objects are common across all the pages. The form and table objects are specific to the webpage. We have created page objects for the following -

header_object.py models the header objects like logo and tag-line and the hamburger menu as page objects. Since the hamburger menu is complex, we modeled it as a separate object in hamburger_menu_object.py. The hamburger menu has a bunch of options that can be clicked and Hovered over. These class models the hamburger menu object as a Page Object

footer_object models the footer objects like menu and copyrights as page objects.

form_object.py models the form on the Selenium tutorial page as page objects. The form consists of some input fields, a dropdown, a checkbox and a button

table_object.py consists of a class that models the table on the Selenium tutorial page as page objects.

The tutorial_main_page.py class models as the main Selenium tutorial page. This page consists of a header, footer, form and table objects.
<pre lang='python'>
from header_object import Header_Object
from footer_object import Footer_Object
from form_object import Form_Object
from table_object import Table_Object</pre>

**tests** - This folder consists of sample test scripts to validate the workflow in the web application. The test is very easy to read and need not be modified in case of any underlying changes to individual pages. Using the page object model, it becomes easy to add new test methods without bothering about the details of the page elements. Any change to the page elements do not affect the test script just changing the locators.py is enough. For example, in our case, if there are any changes in the landing page, it would suffice if we make changes to the page object and locator file. 

utils - 

