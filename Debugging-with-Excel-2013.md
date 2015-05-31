### Confirming whether your template works correctly on Excel2013

#### 1. Launching a Web server for E2D3 development.

Start a Web server by inputting 'e2d3' command.

```bash
[E2D3] Webserver(SSL) started at https://0.0.0.0:8443
```

will be displayed when Excel is ready to refer to templates in a *local server.

#### 2. Launching E2D3 on Excel

*Insert E2D3 on Excel (Insert -> Office Add-ins (Office Apps) -> search "E2D3" from Store).

#### 3. 4. Referring to a Local server

Click E2D3 desktop once, and click Ctrl key five times.

A link, "Go into delegate mode", will be appear on the right top.


<p align="center"><img src="images/delegate.jpg" width="600" /></p>

Click the link and select "Yes (Y)" on Security warning. Warning appears because *Self Signature Certification is applied to *allow HTTP access to local host.

![](http://e2d3.org/wp-content/uploads/2015/05/securityAlert.jpg)

After the warning, access log of ***web server that you are using for E2D3 development will be shown.


Now templates developed in *local server is ready *to load and you can open it on *your web browser to debug.

You can activate LiveReload function on Excel 2013 with altering Internet Options as followings;

1. Open Internet Option

2. Open Security tab

3. Select Local Intranet

4. Click "*Site" button

5. Uncheck all check boxes


After completing the settings as above and reboot Excel, you can refer to a template in local server and template will be reloaded whenever it is saved * on Editor.