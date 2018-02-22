
# Pythonic Selenium and Appium automation framework

* Introduction
* Installation
* Repository details
* Example
* Usage
* Utilities


**Introduction**

***

Welcome to the qxf2-page-object-model wiki! A Pythonic GUI and API test automation framework to write Selenium and Appium tests in Python using the Page Object pattern. It comes with many useful third-party integrations like CircleCI, Jenkins, Slack, email, TestRail,pytest, browserstack, sauce labs etc., and helps you get started with QA automation quickly. This repository is developed and maintained by Qxf2 Services (https://qxf2.com)

**Installation**

***


a) Install Python 2.x

b) Add Python 2.x to your PATH environment variable

c) If you do not have it already, get pip (NOTE: Most recent Python distributions come with pip)

d) pip install -r requirements.txt to install dependencies

e) Get setup with your browser driver. If you don't know how to, please try:

For Chrome: https://sites.google.com/a/chromium.org/chromedriver/getting-started

For Firefox: https://developer.mozilla.org/en-US/docs/Mozilla/QA/Marionette/WebDriver	#Note: Check firefox version & selenium version compatibility before downloading geckodriver.

f) [ADVANCED and OPTIONAL] Update 'conf/remote_credentials.py' if you want to run on BrowserStack/Sauce Labs

g) [ADVANCED and OPTIONAL] In case you have TestRail Integration update the 'conf/testrail.conf' with proper case ids. Also update the 'conf/testrail.env' with url,user,password.

h) [ADVANCED and OPTIONAL] Refer 'utils/post_test_reports_to_slack.py'and add slack incoming webhook url if you want to post the test reports on Slack channel.

If your setup goes well, you should be to run a simple test with this command:

Chrome: python tests/test_example_form.py -B Chrome

Firefox: python tests/test_example_form.py -B Firefox


**Repository details**

***

a) Directory structure of our current Templates

./

* conf: For all configurations and credential files

* log: Log files for all tests

* page_objects: Contains our Base Page, different Page Objects, DriverFactory, PageFactory

* endpoints: Contains our Base Mechanize, different End Points, API Player, API Interface

* screenshots: For screen shots

* tests: Put your tests in here

* utils: All utility modules (email_util,TestRail, BrowserStack, Base Logger, post_test_reports_to_slack) are kept in this folder
 

conf -  All the configurations and credential files are maintained in the .conf file. Each parameter in the conf file is stored as key/value pair. In our framework, we are using conf files for fetching these data values.  For example, the details like name, email, phone, and gender are stored in a conf file as shown below.
<pre lang='python'>
example.py

name = "name"
email = "email"
phone_no = phone_no
gender = "gender"</pre>

The same details can be fetched from the conf file using below code in the test script.
<pre lang='python'>
        `name = conf.name
        email = conf.email
        phone = conf.phone_no
        gender = conf.gender</pre>

log - During the running of test case the user wants some information to be logged in the console. Information could be any detail depends upon the purpose. We need the information which helps the user to understand the test steps or any failure during the test case execution. In our framework, we have written a class Base_Logging() which wraps around Python's logging module.

page_objects - GUI automation for mobile and web applications is implemented in one of the popular model known as Page object pattern. It allows developers to write robust automation scripts that are maintainable. The Page object pattern makes it easy and quick to modify tests to suit corresponding changes in the application’s UI.

Page objects are the objects that represent a webpage. It encapsulates the locators and actions which can be performed on any page. The test will interact with the methods defined in these pages. If the webpage changes, fix needs to be done in one place only. You need to create a Page object for each page of your application or different pages for the different functions you want to implement.

In the Repository, we have two web pages namely -
<ul>
 	<li><a href="https://qxf2.com/selenium-tutorial-main">selenium-tutorial-main</a></li>
 	<li><a href="https://qxf2.com/selenium-tutorial-redirect">selenium-tutorial-redirect</a></li>
</ul>

We have sample tests in the repository that would fill the form in the selenium-tutorial-main page and get redirected to the selenium-tutorial-redirect page when the form is submitted. We have implemented this by defining all the objects and actions in separate pages. The DOM elements in the selenium-tutorial-main page/selenium-tutorial-redirect page and the actions performed on the objects are included in the tutorial_main_page.py/tutorial_redirect_page.py respectively. Developers constantly make changes to the HTML elements in the page. A GUI framework should be robust to handle that changes. If the developer makes any changes to the elements in the selenium-tutorial-main page, by simply updating the script in that particular page object file the developer should be able to run the automation tests.

tests - The regular test scenarios that you would script to validate the workflow in the web application. The test is very easy to read and need not be modified in case of any underlying changes to individual pages. Using the page object model, it becomes easy to add new test methods without bothering about the details of the page elements. Any change to the page elements do not affect the test script just changing the locators.py is enough. For example, in our case, if there are any changes in the landing page, it would suffice if we make changes to the page object and locator file.

utils - 

