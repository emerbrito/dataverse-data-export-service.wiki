This solution aims to provide an alternative to the [Microsoft Data Export Service (DES)][1] which reached end-of-life in November 2022.
The database created by this service is fully compatible with the one from the deprecated Microsoft’s DES. To move your client (e.g.: Power BI) to the new database all you need is to swap your connection string.

![Basic function app diagram.](https://github.com/emerbrito/dataverse-data-export-service/blob/main/images/basic-functionapp-diagram.png)

While the source code includes an implementation of this service as an Azure function and the documentation may be focusing on this implementation, the actual functionality is contained in its own .net 6 project making it possible to implement it as a command line tool, Windows service, docker container and so on.
