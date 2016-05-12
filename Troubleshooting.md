# Updating to latest version

The latest template deployment is located at https://github.com/Azure/parse-server-example.  You can update your deployment source to be this repository and sync.  This will overwrite the files at your site root with the latest version.

In new deployment versions, the parse dashboard is no longer hosted as a site extension.  It can now be found at `https://<appId>:<masterKey>@<site>.azurewebsites.net/parse-dashboard`

# Why are files not being stored in blog storage?

Adapter loading has a bug in Parse Server 2.1.4 which causes initialized adapters to be disarded in favor of the default adapter.   We fixed this by back-porting the fix from Parse and deploying into the Marketplace Template, but early adopters may have received the code with the error in it.  

You can fix this by updating to the latest version or adjusting the filesAdapter code in index.js:
```
var config = {
  ...
  filesAdapter: _ => new AzureStorageAdapter(account, container, options),
  ...
}
```
Note that the default adapter does work - it just doesn't store files in Azure Storage, storing the files in DocumentDB instead.  This can significantly increase the cost of running the service.

# I get the error 'cannot POST /route' from cloud code

Cloud code uses the serverURL property to make requests to your server.  Early versions of the template were missing the '/parse' mount path addition to the serverURL.  You can fix this by updating to the latest version or changing the serverURL code in index.js:
```js
var config = {
  ...
  serverURL: (process.env.SERVER_URL || 'http://localhost:1337') + '/parse',
  ...
}
```