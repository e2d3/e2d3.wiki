### ◎Issue
You cannot switch to delegate mode in Excel 2013, 2016, online.

###◎How does this happen?
1. Open simple server and type "E2D3" in command line.
2. Start the application and click Insert -> My Apps -> E2D3 in Excel 2016.
3. Click the screen of the application and click Ctrl key 5 times then click "Go into delegate mode"

You can switch to delegate mode in the web browser although you cannot view the codes for the graph. The security warning dialog will not be shown.

###◎Cause To deny the unauthorized access to the websites with self-signed SSL certificate.

When you access to https://localhosts:8443, the self-signed SSL certificate will be shown.
As stated in [Debugging with Excel 2013](https://github.com/e2d3/e2d3/wiki/Debugging-with-Excel-2013), you can access to https://localhosts:8443 by authorizing the security warning pop up.
However, it does not work in some browsers and environments and there will be no warning popup.
In this case, you need to manually get the certificate through self-signed SSL certificate (https://localhosts:8443) and implement it in your browser. Then you can access to https://localhosts:8443 by clicking delegate mode 5 times.


###◎How to solve the issue
Follow the procedures below.

（１）Export the Certificate

* Go to the website of a self-signed SSL certificate, whose URL starts with https.
* Click the rock icon in the URL address bar of the browser.
* Choose "preference of the certificate" on the "connection" tab.
* As the window of the certificate opens, you click the button "make a copy in a file" on the "detail" tab.
* Press the "Next" button in the certificate export wizard.
* Choose the type "PKCS#7 certificate" as an export file format. Then press the "Next" button.
* Press the "refer" button and select a certain folder to save. Then press the "Next" button.
* Press "finish, close, complete" button and close the certificate export wizard to complete the export procedure.


（２）Import the Certificate
* Select "Menu" button of your Browser to open the "Setting" window.
* Select the command "view the details of setting" and press the "certificate manager" button for HTTP/SSL.
* Press the "import" button in the new window.
* Press the "Next" button in the certificate import wizard.
* Chose the certificate file to import.If you press the "refer" button, you can find the certificate file which you have exported.
* To choose the certificate store, select the "Trusted Root Certification Authorities" with the "refer" button. Then press the "Next" button. 
* Close the window as the import process have been completed.

（３）check

* Close the browser. Restart the machine.
* Go to the website of a self-signed SSL certificate, whose URL starts with https.

Now you can see the rock icon in the URL address bar has been changed.

[reference](http://yanor.net/wiki/?Windows-%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%2FChrome%2F%E8%87%AA%E5%B7%B1%E7%BD%B2%E5%90%8DSSL%E8%A8%BC%E6%98%8E%E6%9B%B8%E3%81%AE%E3%82%B5%E3%82%A4%E3%83%88%E3%82%92%E8%A8%B1%E5%8F%AF%E3%81%99%E3%82%8B)


If there is no progress after you follow all the procedures above, update E2D3 to the latest version. It may help you.
