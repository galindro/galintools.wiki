# get_instances

Use this script to get a list of running AWS Linux EC2 instances and transform this list into environment variables with ssh connection information.

## How to use

For each instance that you wish to be find by this script, you need to add three tags: 

* ssh_user: the user used to connect in the instance (ubuntu)
* ssh_port: the ssh port (22)
* ssh_key: the ssh key (my_key.pem)
* Name: put a name in you instance **without spaces**

Download your keys into a directory in your station and save the path in your mind. Let's assume that you choose ~/.aws_keys/

Create an alias into .bashrc or .profile:

```bash
. /opt/galintools/bin/get_instances

alias ec2hostssa-east-1="rm -f /tmp/hosts_sa-east-1.tmp ; fn_hosts sa-east-1 ~/.aws_keys/ ; source /tmp/hosts_sa-east-1.tmp ; rm -f /tmp/hosts_sa-east-1.tmp"
```

The above example will:

* Source the script
* Make sure to remove the temporary file created by script
* Call the function fn_hosts with two parameters: the region to search for instances and the ssh keys directory
* Source the temporary file created to create the environment vars
* Remove the temporary file created by script

Now you can access your instances by doing this:

eval $instancename_region_instanceid

_**NOTE 1**_: if you named your instances with a minus sign ( - ) it will be converted to underscore ( _ ) to be possible to source the environment variable. 

_**NOTE 2**_: The variable name will be lower case even if the instance name is upper case

_**NOTE 2**_: The variable will be constructed with the following pattern: instancename_region_instanceid
