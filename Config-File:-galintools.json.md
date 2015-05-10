# galintools.json

This configuration file is used to set default values of constants and logging behaviour. The syntax used for make the configuration is [json](http://www.json.org/).

# Configuration parameters

## Logging

To configure logging behaviour, you need to change parameters inside "log" section. Those parameters obey the [Configuration dictionary schema](https://docs.python.org/2/library/logging.config.html#logging-config-dictschema) of Python's logging.config module.

Each script could overwrite this config declaring the same "log" section on it's configuration file.

## Constants

All of these constants are used by all (or at least one) galintools script(s) and module method(s)

* DEFAULT_REGION: Defines the [Amazon default region](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html)

* AWS_STATUS_PAGE: Defines the [Amazon status page URL](http://status.aws.amazon.com/)

* AWS_INSTANCE_STATES: Defines the possible [Amazon EC2 instance states](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)

* AWS_TRUSTED_ADVISOR_CATORIES: Defines the Trusted Advisor check categories to be used in [boto.support.layer1.SupportConnection.describe_trusted_advisor_check_summaries](http://boto.readthedocs.org/en/latest/ref/support.html#boto.support.layer1.SupportConnection.describe_trusted_advisor_check_summaries) method

* ZABBIX_SENDER_BIN: Binary location of [Zabbix Sender](https://www.zabbix.com/documentation/2.4/manual/concepts/sender)

# Default configuration
https://github.com/galindro/galintools/blob/master/etc/galintools.json
