The Alert popup has a configuration class that allows you to change some basic things like alerts and settings file paths, window title, and logging method.

Use your indicator "Initialize" or cBot "OnStart" method to change the configuration:

```c#

        protected override void Initialize()
        {
            // Using API default Print method for logging
            cAlgo.API.Alert.Types.Configuration.Tracer = Print;
            // Changing the alert window title
            cAlgo.API.Alert.Types.Configuration.Title = "My Alerts"
            // Changing file paths
            cAlgo.API.Alert.Types.Configuration.AlertFilePath = "C:\\Users\\my_system\\Documents\\cAlgo\\alerts.csv";
            cAlgo.API.Alert.Types.Configuration.OptionsFilePath = "C:\\Users\\my_system\\Documents\\cAlgo\\PopupOptions.xml";
        }

``` 