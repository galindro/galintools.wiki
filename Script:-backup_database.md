# backup_database

Use this script to execute database backups.

## Currently databases supported
MySQL

MongoDB

## How to use

This script will execute a database backup based on a configuration file. It is capable to make backup syncronization as it is finish each database dump. After each backup has done, it could send data to zabbix server for monitoring the backup state. The template is located in a separated project.

To execute backups it uses database backup tools, like mysqldump for MySQL and mongodump for MongoDB.

## Config file

### Sections

* Default
  * **_zabbix_server_**: IP or FQDN of Zabbix Server
  * **_zabbix_host_**: Registered Zabbix host that will receive data
  * **_zabbix_conf_**: Location of Zabbix Agent conf
  * **_zabbix_sender_opts_**: Options to use in zabbix sender. The defaults are: -vv -z _zabbix_server_ -s _zabbix_host_ -k _zabbix_key[zabbix_key_param,server]_
  * **_parallel_process_**: How many database backup tool must be executed in parallel. For example: if you select all databases from a MySQL instance that have 30 databases and set this parameter to 15, the script will execute 15 mysqldump processes for each database in parallel. So, as the dumps are completed, it will get the next database to backup and put into the execution array, trying to keep as maximum executions as possible, but never exceeding the defined limit.
  * **_mysqldump_bin_**: Absolute path of mysqldump binary
  * **_mongodump_bin_**: Absolute path of mongodump binary
  * **_aws_cmd_**: Absolute path of aws binary. It is used for S3 sync

* Jobs
  *

```json
{

  "Default" : {
    "zabbix_server" : "zabbix.domain.com",
    "zabbix_host" : "Backup_Server",
    "zabbix_conf" : "/etc/zabbix/zabbix_agentd.conf",
    "zabbix_sender_opts" : "",
    "parallel_process" : "10",
    "mysqldump_bin" : "/usr/bin/mysqldump",
    "aws_cmd" : "/usr/local/bin/aws"
  },

  "Jobs" : [
    {
      "job_name" : "mysql",
      "server" : "10.0.0.1",
      "user" : "root",
      "password" : "secret",
      "databases_regexp" : "*",
      "destination" : "/backup/",
      "zabbix_key" : "backup",
      "zabbix_key_param" : "mysql_amazon_local",
      "backup_window_hours" : 2,
      "compression" : {
        "algorithm" : "gzip",
        "level" : "9"
      },
      "replication" : {
        "azure" : {
          "account_name" : "account",
          "account_key" : "secret",
          "container" : "backup",
          "zabbix_key" : "backup",
          "zabbix_key_param" : "mysql_blobstorage_azure"
        },
        "rsync" : {
          "user" : "backup",
          "host_dest" : "server",
          "ssh_key" : "~/.ssh/id_rsa",
          "zabbix_key" : "backup",
          "zabbix_key_param" : "mysql_rsync_azure"
        },
        "s3" : {
          "aws_s3_bucket_name" : "my_bucket",
          "aws_region" : "sa-east-1",
          "aws_s3_bucket_path" : "/backup/",
          "zabbix_key" : "backup",
          "zabbix_key_param" : "mysql_s3_my_bucket"
        }
      },
      "post_tasks" : {
        "move" : {
          "to" : "/backup/"
        }
      }
    },
    {
      "job_name" : "mongodb",
      "server" : "10.0.0.3",
      "bkp_type" : "mongodb",
      "databases_regexp" : "(^db(?!-demo))",
      "destination" : "/backup_mongodb/",
      "zabbix_key" : "backup",
      "zabbix_key_param" : "mongodb_amazon_local",
      "backup_window_hours" : 2,
      "compression" : {
        "algorithm" : "bzip2",
        "compresslevel" : "9"
      },
      "replication" : {
        "s3" : {
          "aws_s3_bucket_name" : "my_bucket",
          "aws_s3_bucket_path" : "/backup_mongodb/",
          "aws_region" : "us-east-1",
          "zabbix_key" : "backup",
          "zabbix_key_param" : "mongodb_s3_my_bucket"
        }
      }
    }
  ]

}

```

### Tags

Some tags can be used on instance and on volume(s) at same time. In this case, to control which value is used, the script considers the value of the tag configured on volume, overwriting the instance tag's value.

#### Instance only tags

* **backup_instance_state**: this tag controls the state in which the instance must be in to execute snapshots. 
  * This tag is required
  * Possible values: running or stopped

#### Instance / Volume tags

* **backup_retention_days**: this tag controls the snapshots retention in days. 
  * Default: 10

* **backup_ignore_retention_if_state_differs**: If the current state of the instance differs from the state configured in **backup_instance_state** tag, the retention policy will be ignored. 
  * Default: true 
  * Possible values: true or false

* **backup_exec**: execute backup? 
  * This tag is required
  * Possible values: true or false
