# toystore-manifests

Kubernetes files for the Brightwork toy store. Argo CD will read them and update the cluster.

| Folder | Namespace | Copies of each app |
|---|---|---|
| `staging/` | `toystore-staging` | 1 |
| `prod/` | `toystore-prod` | 2 |

## Made by hand in each namespace

This repo is public, so passwords never go in Git.

| Object | Name | What is inside |
|---|---|---|
| Secret | `backend-database` | `DATABASE_URL`, the RDS address, user and password |
| ConfigMap | `rds-ca` | `rds-ca.pem`, Amazon's public certificate for RDS |

`DATABASE_URL` looks like this:

```
postgres://USER:PASSWORD@RDS_ENDPOINT:5432/DATABASE?sslmode=verify-full&sslrootcert=/etc/rds/rds-ca.pem
```
