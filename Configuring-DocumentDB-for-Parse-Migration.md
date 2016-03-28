You may use Azure DocumentDB in place of MongoDB for your Parse Server. If you haven't already, you will need to provision a [Parse Server on managed Azure services](https://github.com/felixrieseberg/parse-server-azure/wiki/Creating-a-new-Parse-Server-on-Azure).

**Grab your DocumentDB database connection string**

1. Log into the [Azure Portal](https://portal.azure.com).
2. Click on **All resources** or **App Services** to bring up a list of resources
3. Click on your Parse Server, then **All Settings**.
4. Select **Application settings** on the Settings blade.
5. Scroll down to the **App settings** area.
6. The DocumentDB connection string is is stored under `DATABASE_URI`. The value for the `DATABASE_URI` should resemble the following: `mongodb://documentdb-parse:password@documentdb-parse.documents.azure.com:10250/parse?ssl=true`

**Parse database migration tool**

Once you have your DocumentDB connection string, use the Parse database migration tool to transfer your data (found in the [new Parse.com Dashboard](https://dashboard.parse.com/apps) under _App Settings_ → _General_ → _Migrate to external database_).

You can find additional instructions on the [Parse Migration Guide](https://github.com/ParsePlatform/parse-server/wiki/Migrating-an-Existing-Parse-App#migrating-your-parse-database) to assist in migrating your database.

**Introductory offer available until June 1st 2016**

Customers who deploy the [Parse Server on managed Azure services](https://github.com/felixrieseberg/parse-server-azure/wiki/Creating-a-new-Parse-Server-on-Azure) template by June 1st, 2016 will receive a free DocumentDB account (limited to 10 DocumentDB Standard collections). This free usage will aid in the evaluation of this template and migration of your Parse application. Billing for DocumentDB usage will be enabled on June 1st, 2016.

**Complementary database migration assistance and concierge service**

The DocumentDB team is offering complementary concierge service to all users migrating their Parse database to DocumentDB. If you'd like assistance migrating your database (including adjusting DocumentDB collection limits), please [contact the DocumentDB team](mailto:askdocdb@microsoft.com?subject=Please%20help%20me%20%20migrate%20my%20Parse%20database).