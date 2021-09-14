### Welcome to the matrix-registration wiki!


## Configuration
The config file can be specified as an argument when starting `matrix-registration --config-path /path/to/config.yaml serve`
The following is a detailed description of the config options including examples. The default config can the found [here](/ZerataX/matrix-registration/blob/master/config.sample.yaml)
- **server_location**<br>
The address of your synapse server. Since matrix-registration is in almost all cases on the same machine as the synape server this is most likely http://localhost:8008
- **server_name**<br>
the domain of your server e.g. @matrixuser:<server_name>
- **registration_shared_secret**<br>
- **admin_api_shared_secret**<br>
- **base_url**<br>
- **client_redirect**<br>
- **client_logo**<br>
- **db**<br>
- **host**<br>
- **port**<br>
- **rate_limit**<br>
- **allow_cors**<br>
- **ip_logging**<br>
- **password**<br>
  * min_length
- **username**<br>
  * validation_regex
  * invalidation_regex