FireFox web browser has supported the PKCS#11 standard.

Open FireFox web browser. We will find a "Security Devices" button in its Certificate options page.
![FireFox with OpenSC](https://user-images.githubusercontent.com/64795/31876965-338f8fd4-b7c4-11e7-94b9-f9e8d89560bd.png)

There is a wiki page from OpenSC shows us how to setup FireFox to load OpenSC's PKCS#11 lib:

https://github.com/OpenSC/OpenSC/wiki/Installing-OpenSC-PKCS%2311-Module-in-Firefox,-Step-by-Step

Installing OpenSC PKCS#11 Module in Firefox, Step by Step
---

[title_url]: https://github.com/OpenSC/OpenSC/wiki/Installing-OpenSC-PKCS%2311-Module-in-Firefox,-Step-by-Step#installing-opensc-pkcs11-module-in-firefox-step-by-step


Step-1.) Start Mozilla Firefox.
![](https://github.com/n8felton/OpenSC/wiki/attachments/wiki/MozillaSteps/firefox_64.png)

Step-2.) Click the **Menu Button** and choose **Options**.
![](https://github.com/n8felton/OpenSC/wiki/attachments/wiki/MozillaSteps/FirefoxESR52_1.png)

Step-3.) Click **Advanced** and switch to the **Certificates** tab. Click **Security Devices**.
![](https://github.com/n8felton/OpenSC/wiki/attachments/wiki/MozillaSteps/FirefoxESR52_2.png)

Step-4.) Click on **Load**.
![](https://github.com/n8felton/OpenSC/wiki/attachments/wiki/MozillaSteps/FirefoxESR52_3.png)

Step-5.) Change the **Module Name** to *OpenSC PKCS#11 Module*. Click on **Browse…**.
![](https://github.com/n8felton/OpenSC/wiki/attachments/wiki/MozillaSteps/FirefoxESR52_5.png)

Step-6.) Select the installation directory.
- Windows: `C:\Windows\System32`
- MacOS X: `/Library/OpenSC/lib/`
- Linux: `/usr/lib/`

Click on *opensc‑pkcs11.dll* (Windows) or *opensc‑pkcs11.so* (Linux, MacOS X). Click **Open**.
![](https://github.com/n8felton/OpenSC/wiki/attachments/wiki/MozillaSteps/FirefoxESR52_4.png)

Step-7.) Verify the new module is loaded. Click **OK** to close the Device Manager.
![](https://github.com/n8felton/OpenSC/wiki/attachments/wiki/MozillaSteps/FirefoxESR52_6.png)