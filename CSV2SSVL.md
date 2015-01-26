# Goal

Denim Group created the CSV2SSVL tool to allow organizations with existing scanner data in non-ThreadFix-supported formats to import that data to ThreadFix. If your team uses Excel or other spreadsheets to store data, the CSV2SSVL tool can help ease the ThreadFix adoption process.

# Strategy

CSV2SSVL allows the user to get data from CSV files into ThreadFix by using [the SSVL format](https://github.com/OWASP/SSVL). There are a few steps on either side of actually using the tool.

## Before

First of all, you must have data in the CSV format. If you have excel sheets, you can get CSV-formatted data by opening the file in Excel, clicking Save As..., selecting CSV from the list of formats, and clicking Save.

Second, the file must contain a unique ID for each vulnerability. This can just be the line number, but the SSVL format requires a "Native ID." This can be your external tool's ID or your internal tracking ID. As long as the ID maintains consistency between runs, ThreadFix will be able to track the vulnerabilities just like normal scanner exports.

Third, CSV2SSVL requires that vulnerability types be in the [numeric CWE format](http://cwe.mitre.org/). If you have text names for vulnerabilities, you will need to convert them to numbers in order to get that information into ThreadFix.

Fourth, your Java version must be at least 7 for this JAR to run.

## After

CSV2SSVL produces a SSVL file, but you must also upload the scan file to ThreadFix, manually or through our [command line interface](https://github.com/denimgroup/threadfix/wiki/Command-Line-Interface).


# How to Run

We have packaged CSV2SSVL as a command-line JAR file. An interactive prompt walks the user through configuration if run with no arguments. At the end of the interactive session, the user can export the configuration to a file to be reused later. CSV2SSVL will also print the command to reuse configuration.

## Interactive mode

The basic command to run CSV2SSVL will be:

`java -jar csv2ssvl.jar`

The steps for interactive configuration are:

### 1. Optionally load configuration

CSV2SSVL will allow the user to load an existing configuration file if one is present. If a configuration file is entered, then CSV2SSVL will check the configuration file and only prompt for steps 2 and 3 if necessary.

### 2. Get header information (column names)

CSV2SSVL needs to know about the header names in the CSV file. If the headers are the first line in the file, CSV2SSVL will prompt for the file path. Then it will read headers from the first line in the supplied file and confirm its results with the user.

If the first line of the file contains vulnerability data, then CSV2SSVL will prompt the user to input the header names and confirm.

### 3. Confirm header mappings

CSV2SSVL has a list of default column names. If your file uses other names for its column headers, then CSV2SSVL needs to be configured to recognize your header names properly. For instance, CSV2SSVL needs the CWE ID for each line. If your file has the CWE ID in the "Vulnerability Type" column instead of the "CWE" column, then CSV2SSVL will fail to parse the data.

After header names are entered, CSV2SSVL checks its header configuration and prints results to the user. 

Before configuration
```
Failure: configured header 'Severity' for field 'Severity' was not found in headers.
Failure: configured header 'CWE' for field 'CWE' was not found in headers.
Failure: configured header 'Source' for field 'Source' was not found in headers.
Failure: configured header 'url' for field 'url' was not found in headers.
Failure: configured header 'parameter' for field 'parameter' was not found in headers.
Failure: configured header 'NativeID' for field 'NativeID' was not found in headers.
You must configure a value for native ID.
Failure: configured header 'ShortDescription' for field 'ShortDescription' was not found in headers.
Failure: configured header 'LongDescription' for field 'LongDescription' was not found in headers.
```

If there are failures where there shouldn't be, answering 'y' to the next question will prompt you with each of these questions:

```
Please input the name of the header for Severity (One of 'Information', 'Low', 'Medium', 'High', 'Critical' or a number from 1 to 5) or 'skip' to keep default value (Severity)
Please input the name of the header for CWE (number, ex. 79) or 'skip' to keep default value (CWE)
Please input the name of the header for Source (Origin of finding ex. Manual Testing or 'skip' to keep default value (Source)
Please input the name of the header for Path (String, ex. /login.jsp) or 'skip' to keep default value (url)
Please input the name of the header for Parameter (String, ex. username) or 'skip' to keep default value (parameter)
Please input the name of the header for ID (identifying String, ex. 72457) or 'skip' to keep default value (NativeID)
Please input the name of the header for Short Description or 'skip' to keep default value (ShortDescription)
Please input the name of the header for Long Description or 'skip' to keep default value (LongDescription)
```

After answering with the correct column names for each piece of information, the configuration check will run again. If done correctly, it should look something like this:
```
Success: configured header 'severity' for field 'Severity' was not found in headers.
Success: configured header 'VulnType' for field 'CWE' was found in headers.
Success: configured header 'Scanner' for field 'Source' was found in headers.
Success: configured header 'Location' for field 'url' was found in headers.
Success: configured header 'Injection Point' for field 'parameter' was found in headers.
Success: configured header 'ID' for field 'NativeID' was found in headers.
Success: configured header 'Text' for field 'ShortDescription' was found in headers.
Failure: configured header 'LongDescription' for field 'LongDescription' was not found in headers.
```

It is not necessary for every header to match, but headers that do not match will not be present in ThreadFix.

### 4. Enter input and output files

If the path to the CSV file was not entered in step 1, CSV2SSVL will prompt the user to enter the path to the input file. The user must also enter the output file path. Alternatively, submitting 'stdout' for the output file name will print to standard output.

### 5. Optionally save configuration

CSV2SSVL will ask the user whether and where to save configuration for future runs. CSV2SSVL skips this step if the user loaded configuration earlier in the process.

## Non-interactive mode

The arguments for the non-interactive CSV2SSVL mode are:

`java -jar csv2ssvl.jar -configFile={path to config file} -file={path to CSV file}`

CSV2SSVL will prompt the user for any configuration missing from the file.
