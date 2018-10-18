Welcome

cTrader Alert Popup is an open source free ".Net framework" library for showing an alert popup on your cTrader indicators and cBots.

You just have to reference the library DLL files on your indicator/cBot and then call the "Notifications.ShowPopup" method in your code.

The popup is a WPF window which shows a list of all triggered alerts, each alert has this attributes:

* Symbol
* Time
* Triggered By
* Price
* Trade Side
* Comment
* Timeframe

Your indicator/cBot user can show/hide the columns and it will remember the user settings in the future alert triggers.

The user can enable other alerts like email, sound, and telegram in popup settings page.

Everything is managed by popup itself and you just have to call the show method.