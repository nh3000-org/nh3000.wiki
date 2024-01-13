Helper function to perform intelligence gathering from devices. This program reads a STDIN in 4k buffers.  The buffer is analyzed to find patters and report those patters to a NATS server.

## NHLOG

* loglang - prompting language
* serverip - ip or dns of NATS server
* logpattern - text to look for
* logalias - identifier of post

tail -f LOGFILE | nhlog -loglang ENG -serverip 127.0.0.1 -logpattern ERR -logalias SHORE-CAM-01

## Use Case

Log capture for devices with reporting.

