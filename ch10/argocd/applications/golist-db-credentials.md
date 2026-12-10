# Chapter 10 MariaDB credentials

Before syncing the App of Apps, provision `golist-db-credentials` in the
`golist-app-of-apps` namespace. The MariaDB chart reads these keys from the
Secret:

- `mariadb-root-password` holds the root password used by MariaDB health probes.
- `mariadb-password` holds the `golist` password, which is `golist` in this lab
  to match the API ConfigMap.

For an existing database, use the passwords stored in MariaDB. Replacing a
Secret does not change the accounts on the persistent volume. Keep the Secret
with your database backups and store the root password outside Git.
