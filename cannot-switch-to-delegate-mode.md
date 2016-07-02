### ◎Issue
You cannot switch to delegate mode in EXCEL2013, 2016, online.

###◎How does this happen?
1. Open a basic web server and type "E2D3" in command line.
2. Start the application and click Insert -> My Apps -> E2D3 in Excel 2016.
3. Click the screen of the application and click Ctrl key 5 times then click "Go into delegate mode"

You can switch to delegate mode in the web browser although you cannot view the codes for the graph. The security warning dialog will not be shown.

###◎Cause To deny the unauthorized access to the websites with self-signed SSL certificate.

When you access to https://localhosts:8443, the self-signed SSL certificate will be shown.
As stated in [Debugging with Excel 2013](https://github.com/e2d3/e2d3/wiki/Debugging-with-Excel-2013), you can access to https://localhosts:8443 by authorizing the security warning pop up.
However, it does not work in some browsers and environments and there will be no warning popup.
In this case, you need to manually get the certificate through self-signed SSL certificate (https://localhosts:8443) and implement it in your browser. Then you can access to https://localhosts:8443 by clicking delegate mode 5 times.

###How to solve this situation
Please process following methods;

1. Export to certification
-Access to "a self signed SSL certification" (URL starts "https")
-Click key icon which placed beggining of address bar
-Click "Information of certification" in connection tab
-Select "detail" tab and press "copy in your file"
-Click "next" button
-Select "certification of PKCS#7" for export file type and go to next
-Please save the file in your PC as you like, and go to next.
-Close the wizard browser after exported this file

2. Import to certification
-Open "settings" from menu button in Chrome
-Press "import" button after open the window
-Press next button after opend import wizard of certification
-Select exported certification which you saved process 1., select next button
-Press "reference" button and select certifying authority which trusted route, press next button
-Close window after completed import a certification.

3. Verification
-Close Chrome browser, re-start Chrome browser
-Access to "a self signed SSL certification" (URL starts "https")

Please confirm if key icon which placed address bar has changed.

[出典先](http://yanor.net/wiki/?Windows-%E3%82%A2%E3%83%97%E3%83%AA%E3%82%B1%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3%2FChrome%2F%E8%87%AA%E5%B7%B1%E7%BD%B2%E5%90%8DSSL%E8%A8%BC%E6%98%8E%E6%9B%B8%E3%81%AE%E3%82%B5%E3%82%A4%E3%83%88%E3%82%92%E8%A8%B1%E5%8F%AF%E3%81%99%E3%82%8B)

###4. Others
###If you haven't solve this problem as above process, please try to update for latest version of E2D3. 

