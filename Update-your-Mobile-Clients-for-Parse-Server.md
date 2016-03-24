Follow the instructions in the [Parse Migration Guide](https://github.com/ParsePlatform/parse-server/wiki/Parse-Server-Guide#using-parse-sdks-with-parse-server) to assist in updating your mobile clients.  To follow those instructions, you will need the following information:

* Application Id
* Server Name

A client ID is not required.

You named the server when you created it.  If you named your site `contoso-mobile`, for example, your site would be `https://contoso-mobile.azurewebsites.net/parse`.  Some mobile platforms (e.g. Android) require a trailing slash.

Your application Id can be obtained from the Azure Portal:

1. Log into the [Azure Portal](https://portal.azure.com).
2. Click on **All resources** or **App Services** to bring up a list of resources
3. Click on your Parse Server, then **All Settings**.
4. Select **Application settings** on the Settings blade.
5. Scroll down to the **App settings** area.
6. Your application Id is named `APP_ID` - it will be a GUID.
