The service uses the built-in table (entity) change tracking capability to synchronize data. Change tracking allows the service to reliably retrieve only the changes between the last and current call to the dataverse API.
The following tasks are performed for each synchronized table (entity) every time the service runs:
1.	Determine whether change tracking is enabled and if not, enable it.
2.	Create the SQL table if it not already exists or compare the schema of an existing table to most up to date metadata and update the SQL table if necessary (drop, create or update columns).
3.	Use the last data token (stored in the SQL database) to determine which data to synchronize. If there is no data token it is most likely the first call to the API and all data from the table will be copied.
4.	Store the current data token which will be used in the next call to the API.
