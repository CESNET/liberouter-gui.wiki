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

