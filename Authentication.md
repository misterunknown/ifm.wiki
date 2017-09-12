The IFM provides a simple authentication. Note that the permissions are always the same, so you can't have different users with different permissions out-of-the-box.

To activate the authentication you have to set `auth` to 1 and set a valid value for `auth_source`.

## authentication mechanisms
Currently there are three supported authentication sources:
* inline
* file
* ldap

### inline
* syntax: `inline;<USERNAME>:<PASSWORDHASH>`
* `<PASSWORDHASH>` has to be a htpasswd compatible hash. You can generate it via the [htpasswd](https://httpd.apache.org/docs/current/programs/htpasswd.html) utility.

### file
* syntax: `file;<PATH_TO_FILE>`
* The file should be a valid htpasswd file. It can be generated using the [htpasswd](https://httpd.apache.org/docs/current/programs/htpasswd.html) utility.

### ldap
* syntax: `ldap;<SERVER>;<ROOTDN>`
* `<SERVER>` has to be the ip or name of the server. You can optional specify the port separated with a colon.
* `<ROOTDN>` specifies the rootdn. The IFM prepends "uid=" and the entered username.