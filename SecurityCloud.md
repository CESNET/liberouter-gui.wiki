## Introduction

This web application is a part of the SecurityCloud project. Like nfsen or flowmon, this GUI allows you to visualize and analyze your internet flows collected by the ipfix collector.

The GUI also allows you to perform queries on the flow data using the fdistdump and also to organize and manage export profiles of the ipfixcol.

## Prerequisities

- [rrdtool 1.6+](http://oss.oetiker.ch/rrdtool/pub/?M=D)
- [ipfixcol](https://github.com/CESNET/ipfixcol/) with the following 3rd party plugins:
	* profile_stats (intermediate)
	* profiler (intermediate)
	* lnfstore (storage)
- [fdistdump](https://github.com/CESNET/fdistdump)

## Configuration

The gui module relies on a specific configuration of fdistdump and ipfixcol, which is extra important if you intent to use the distributed environment. Namely the tree structure of profile configuration must be the same as file structure where the profile data (rrd and nfcapd files) are stored. For example, I could have profile `live`, separating ipv4 and ipv6 traffic and then a subprofile of it called `emails` that filters smtp, pop3 and imap communication. I want all of my data placed within folder `/data`. My file structure will have `live` profile stored at `/data/live` and `email` profile stored at `/data/live/emails`. Now in case I use distributed environment with two slaves called `slave1` and `slave2`, my file structure will look like this:
```
/data/slave1/live
/data/slave1/live/emails
/data/slave2/live
/data/slave2/live/emails
```

**NOTE:** Slave names are substitued with `%h` code within `<directory>` tag of ipfixcol configuration.