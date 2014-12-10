## Overview
When reporting errors or trying to debug unexpected behaviors in ThreadFix, it helps to know where to find logs and error messages that are generated. In addition, it can be helpful to increase the amount of logging in order to get access to more thorough debug information. This document describes where ThreadFix logs messages and error conditions as well as how to increase the amount of logging for deeper debugging.

## System Error Messages

ThreadFix attempts to trap error conditions and return sensible error messages to the user. In cases where unexpected Exceptions are thrown, these are trapped and the Exception messages are saved to the ThreadFix database. These messages can be found via the XYZ menu. See the screenshot below:

## Log Messages

ThreadFix also uses Log4j to log events to text files. These files can be found in XYZ in the standard Tomcat installation.

By default, messages at INFO level and above are logged to the file. To increase the amount of logging, 