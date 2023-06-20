Gonarch relies in **/etc/gonarch.conf** to fetch basic information about the server where it's installed. Let's have a look to the options you can change here. It's important to keep in mind that any change in teh config file will require to restart the 3 Gonarch services.

### workspace

*   **name**: workspace name. It's defined during installation but can be changed anytime

*   **url**: Not implemented

*   **ip**: IP used to expose the connection endpoint. This value cannot be changed once it's configured

*   **backend\_dbname**: SQLITE3 database location. By default is in the same place as Gonarch

*   **env**: If the environment defined here is any other than production, the APi will launch teh flask dev web server to perform debugging.

### mysql\_credentials

*   **user**: Gonarch user in the MySQL databases. By default Gonarch

*   **pass**: Gonarch password in the MySQL databases

### core

*   **logging**
    *   **level**: logging level (INFO, DEBUG)

    *   **path**: Path of the log file for the main module. By default is /var/log/gonarch/core.log

### api

*   **token**: Not implemented

*   **port**: API port

*   **logging**
    *   level: logging level (INFO, DEBUG)

    *   path: Path of the log file for the API module. By default is /var/log/gonarch/api.log

### proxy

*   **template\_path**: HAProxy.cfg template file built in Jinja. It's located by default in the same folder as Gonarch (/opt/gonarch)

*   **port**: Proxy port

*   **logging**
    *   level: logging level (INFO, DEBUG)

    *   path: Path of the log file for the proxy module. By default is /var/log/gonarch/proxy.log

