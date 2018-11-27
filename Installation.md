**Changing Indicator/cBot Access Rights**

To be able to access external libraries via your cTrader indicator/cBot you must set the access right to full access:

```c#
    [Robot(TimeZone = TimeZones.UTC, AccessRights = AccessRights.FullAccess)]
    public class AlertTester : Robot
```

**NuGet (Recommended)**

Open your indicator/cBot with Visual Studio:

![Opening cTrader Indicator/cBot with Visual Studio](https://www.algodeveloper.com/wp-content/uploads/github/ctrader_alert_popup_0.png)

First of all, change your indicator/cBot ".Net framework" version to 4.5:

![Changing cTrader Indicator/cBot .Net Framework Version](https://www.algodeveloper.com/wp-content/uploads/github/ctrader_alert_popup_1.png)

Now go to NuGet package manager and search for "cAlgo.API.Alert":

![cTrader Indicator/cBot NuGet Package Manager](https://www.algodeveloper.com/wp-content/uploads/github/ctrader_alert_popup_2.png)

Click "Install" and wait for it to finish the installation, for installing it from NuGet Package Manager Console use this command:

`Install-Package cAlgo.API.Alert`

Installing via NuGet is recommended as you will be able to easily update/remove the installed package.

**Manually**

In case you don't have Visual Studio you can install it on your indicator/cBot manually just by referencing the DLL files,
download the DLL files from here:

[https://drive.google.com/open?id=1EseTejYN9K7j-yncGCKI62AVsNtLGdS9](https://drive.google.com/open?id=1EseTejYN9K7j-yncGCKI62AVsNtLGdS9)

Or build the DLL files by cloning the project from Github by your self.

Then reference all those DLL files to your cTrader indicator/cBot via cTrader reference manager:

![Opening cTrader Indicator Reference Manager](https://www.algodeveloper.com/wp-content/uploads/github/ctrader_alert_popup_3.png)

![cTrader Indicator/cBot Reference Manager](https://www.algodeveloper.com/wp-content/uploads/github/ctrader_alert_popup_4.png)