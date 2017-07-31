# How to obtain a client id from open.epic for use with NOSH and HIE of One
1. Go to [https://open.epic.com/](https://open.epic.com/).  Click on LOG IN.  Select an OpenID account to use and if you are a new user, open.epic will register you and confirm that you are a real person by sending $0 using your credit card to a Paypal account.
![](https://cloud.noshchartingsystem.com/epic0.png)

2. Once logged in, click on MY APPS and CREATE APP.
![](https://cloud.noshchartingsystem.com/epic1.png)

3. Click on Create a New App
![](https://cloud.noshchartingsystem.com/epic2.png)

4. Under APPLICATION NAME, name your NOSH anything you want.  Under PUBLIC DOCUMENTATION, add `https://github.com/shihjay2/nosh-in-a-box/wiki`, for REDIRECT URLS, add `https://<your_nosh_domain>/nosh/fhir_connect_response`, and select all for FHIR API Scope.  Once saved, it should look like this:
![](https://cloud.noshchartingsystem.com/epic3.png)

5. Your CLIENT ID will be generated and be displayed on the top. Use this ID for the field labeled `open.epic Client ID`. The NONPROD CLIENT ID is the one to enter for the `open.epic Sandbox Client ID`.