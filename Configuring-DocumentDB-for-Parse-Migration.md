If you haven't already, you will need to provision a [Parse Server on managed Azure services](https://github.com/felixrieseberg/parse-server-azure/wiki/Creating-a-new-Parse-Server-on-Azure).

**Grab your DocumentDB database Connection String**

1. Log into the [Azure Portal](https://portal.azure.com).
2. Click on **All resources** or **App Services** to bring up a list of resources
3. Click on your Parse Server, then **All Settings**.
4. Select **Application settings** on the Settings blade.
5. Scroll down to the **App settings** area.
6. The DocumentDB connection string is is stored under `DATABASE_URI`. The value for the `DATABASE_URI` should resemble the following: `mongodb://documentdb-parse:password@documentdb-parse.documents.azure.com:10250/parse?ssl=true`

Once you have your DocumentDB connection string, use the Parse database migration tool to transfer your data (found in the [new Parse.com Dashboard](https://dashboard.parse.com/apps) under _App Settings_ → _General_ → _Migrate to external database_).

You can find additional instructions on the [Parse Migration Guide](https://github.com/ParsePlatform/parse-server/wiki/Migrating-an-Existing-Parse-App#migrating-your-parse-database) to assist in migrating your database.
