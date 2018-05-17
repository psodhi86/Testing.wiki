# How Charles proxy work for Android 6+ :

1.	Configure WiFi + proxy (how Charles requires it). Connect it.

**Set up a proxy**

		* Make your workstation act as a proxy server. To do this, install [Charles](https://www.charlesproxy.com/download/), which is an HTTP proxy/HTTP monitor/Reverse proxy that enables a developer to view all of the HTTP and SSL/HTTPS traffic between their machine and the internet. This includes requests, responses, and the HTTP headers (which contain the cookies and caching information).
		* Launch the proxy tool

**Connect your Device to the Proxy tool**

Enable your device to use your workstation as a proxy by going back to your mobile device’s wifi connection settings and entering your workstation’s network IP address (in Charles: Help > Local IP Address) in the proxy server field, including the port number that you saw in Charles (Proxy > Proxy Settings > Port under HTTP Proxy field).

￼![](https://github.com/psodhi86/Testing/blob/master/images/one.png)

![](https://github.com/psodhi86/Testing/blob/master/images/two.png)

![](https://github.com/psodhi86/Testing/blob/master/images/three.png)

**API calls for HTTPS requests**

If you mobile application uses HTTPS/SSL to secure traffic from clients, you need to enable the “Capture HTTPS CONNECTs,” Decrypt HTTPS traffic,” and “Ignore server certificate errors” on the HTTPS tab. To enable the SSL proxy in Charles, you need to do the following:

	•	Go to Proxy > SSL Proxying Settings

	•	Click add and enter the host name but leave the port empty

![](https://github.com/psodhi86/Testing/blob/master/images/four.png)

   2.  On device, navigate with chrome to chls.pro/ssl to download and install the certificate. Use it to install the certificate as "VPN and apps".
   3.  Put the attribute android:networkSecurityConfig="@xml/network_security_config" to <application> at Manifest.xml
   4.  Create res/xml/network_security_config.xml with content as follows:
 <?xml version="1.0" encoding="utf-8"?>
```xml
<network-security-config>
    <base-config>
        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>
    </base-config>
    <debug-overrides>
        <trust-anchors>
            <certificates src="user" />
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```
   5.  Launch Charles and app and have fun.



