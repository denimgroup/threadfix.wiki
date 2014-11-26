## Overview
Occasionally y

## System Error Messages

ThreadFix attempts to trap error conditions and return sensible error messages to the user. In cases where unexpected Exceptions are thrown, these are trapped and the Exception messages are saved to the ThreadFix database. These messages can be found via the XYZ menu. See the screenshot below.

## Log Messages

ThreadFix also uses Log4j to log events to text files. These files can be found in XYZ in the standard Tomcat installation.

By default, messages at INFO level and above are logged to the file. To increase the amount of logging, 