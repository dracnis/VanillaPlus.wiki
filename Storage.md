This is in storage folder, it can be found at `/plugins/VanillaPlus/Storage.yml`

Create storage, by default use only one but if you want you can split storage. Node name is alias for storage.

## `SQLITE` ( Free )

Default storage type, not improved for big server.

```
Main:
 TYPE: SQLITE
 HOST: localhost
 BASE: VP
```
## `MySQL` ( Powered )

The classic MySQL, require MySQL 5.6.5 or latest.

```
Main:
 TYPE: MySQL
 HOST: localhost
 BASE: VP
 PORT: 3306
 USER: root
 PASSWORD: ""
```