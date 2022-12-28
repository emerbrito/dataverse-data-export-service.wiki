These are the settings required to run the service.
Torun it locally, create a "local.settings.json" file in the root of the Azure function project and copy the following settings to it.
This file should be ignored by source control.

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet",

    "ScheduleCronExpression": "*/15 * * * *",
    "ClientId": "[ENTER_YOUR_CLIENT_ID_HERE]",
    "ClientSecret": "[ENTER_YOUR_CLIENT_SECRET_HERE]",
    "DataverseInstanceUrl": "[ENTER_YOUR_DATAVERSE_URL_HERE]"
  },
  "ConnectionStrings": {
    "StoreConnectionString": "[ENTER_YOUR_SQL_CONNECTION_STRING_HERE]"
  }
}
```
The file location within the solution.

![Solution view](https://github.com/emerbrito/dataverse-data-export-service/blob/main/images/solution-local-settings-json.jpg)

Whenever possible, you should use Visual Studio to manage user secrets.
In this case you would remove the client ID and secret from the local.settings.json (no minimize the possibility of it leaking to source control) and add them here instead:

![manage user secrets](https://github.com/emerbrito/dataverse-data-export-service/blob/main/images/solution-manager-use-secrets.jpg)
