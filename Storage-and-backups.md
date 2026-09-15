# Storage and backups

A Caelestis server has two kinds of durable data: relational records and application objects. Back up
both. A restored database without its artwork and tile objects is not a complete server.

## Relational records

| Adapter | Use it when | Important rule |
| --- | --- | --- |
| SQLite | One small server with a durable local volume | Keep the database, WAL, and owner files together on a filesystem with POSIX locks. Network filesystems are unsupported. |
| PostgreSQL or CNPG | You operate a writable primary with managed failover | Connect directly or with session pooling. Use the application database owner, not the superuser. |
| MariaDB 11.8 | Your infrastructure already runs a writable MariaDB primary | Use one InnoDB session for the ownership lock. It fails closed if that session disconnects. |

Do not point unrelated Caelestis servers at the same database.

## Application objects

Use the filesystem for a small single-host install. The object directory is adapter-owned. Do not edit
or clean files inside it by hand.

Use S3-compatible storage when the object data needs to live outside the host. The provider must
support object get, put, delete, bucket listing, and conditional creation with If-None-Match. The
server does not create the bucket for you.

Use a dedicated bucket for one Caelestis server. Do not share a bucket across unrelated database
instances.

## Back up before risk

Before an upgrade, migration, manual repair, or storage change:

1. Stop application writes.
2. Capture the relational database with its normal consistent-backup tool.
3. Capture the matching filesystem directory or S3 bucket.
4. Record the app image or chart version beside the backup.
5. Test a restore into an isolated environment before you need it.

For PostgreSQL, include coordinator tables and token records. CNPG's database backup does not include
the application object bucket. For SQLite, include the database, its WAL, and its owner file while
the application is stopped.

## Restore as a pair

Restore the database and the object backup from the same point in time. Then start the matching
previous image if you are rolling back. Do not try to cure a failed migration with an application-only
rollback.

## Check the restored server

Open the dashboard after a restore. Confirm that a known template, its progress meter, and its map
view load together before accepting new writes.

![A dashboard template page with its progress meter and map view.](images/dashboard/template.png)

See [Deployment and upgrades](Deployment-and-upgrades) for the exact migration sequence.
See [S3 object storage](S3-object-storage) for local MinIO and external S3 configuration.
