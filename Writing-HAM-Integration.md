# Introduction

This guide describes the process of writing new integration for ThreadFix's HAM system. The guide still needs more work, and feedback would be much appreciated.

# What is HAM?

HAM stands for Hybrid Analysis Mapping. ThreadFix uses HAM to match static and dynamic scanner results by parsing source code. Static file paths and dynamic URL paths without source information can be impossible when the application uses a framework like Spring MVC. The goal of parsing source is to create mappings from static files to dynamic paths so that results from Spring MVC and other higher-level frameworks can be reliably merged. This article contains information about the HAM data structures and how to parse them from source.

More information about how HAM data is used can be found [here](HAM-Merging-Process).

# General Guidelines

1. Write unit tests! This is the only dependable way to test the many separate parts of HAM integration. These should include (at a minimum) tests for every parser, tests for code that assembles data into `Endpoint`s, and tests that run the whole engine against sample projects.
2. Use stream parsing and try to avoid regular expressions. Implementations that use `BufferedReader` and regular expressions to parse through code are prone to many more coding errors than `StreamTokenizer` and state machines.


# FrameworkType enum

First, you'll need to update the FrameworkType enum and add your new framework. Make sure the `public static FrameworkType getFrameworkType(String input)` method works with the displayName that you give as a constructor argument for the enum.

# Framework Detection

The HAM engine needs a way to determine what kind of code it's looking at so that it can perform the rest of its parsing. This is accomplished by subclassing FrameworkChecker and implementing 

```java
    @Nonnull
    public abstract FrameworkType check(@Nonnull ProjectDirectory directory);
```

ProjectDirectory contains `File getDirectory()` containing the root File for the project. From there, do whatever you need to do to identify the framework. If your framework uses a file called `bacon.rb`, spider the directory and its subdirectories and look for that file. If it's found, return your new FrameworkType enum. Otherwise, return `FrameworkType.NONE`.

# EndpointGenerator

Many classes in the HAM engine are `EndpointGenerator`s. Let's take a look.

```java
public interface EndpointGenerator extends Iterable<Endpoint> {

    @Nonnull
  List<Endpoint> generateEndpoints();
  
}
```

Fairly straightforward--this is any class that can produce `Endpoint`s. Let's take a look at `Endpoint`.

```java
public interface Endpoint extends Comparable<Endpoint> {

    @Nonnull
  Set<String> getParameters();

    @Nonnull
  Set<String> getHttpMethods();

    @Nonnull
  String getUrlPath();

    @Nonnull
  String getFilePath();

    @Nonnull
  String getCSVLine();
  
  int getStartingLineNumber();
  
  int getLineNumberForParameter(String parameter);
  
  boolean matchesLineNumber(int lineNumber);

  ... rest omitted for brevity
}
``` 

An `Endpoint` represents a space on your application's attack surface. All of the data is required for a successful HAM integration. To produce an `Endpoint` implementation, you have to know where all of this data comes from. 

For Spring MVC, `@Controller`s contain most of the data. `@RequestMapping` annotations contain routing information including the url and HTTP methods. Parameters are found in `@RequestMapping` annotated method arguments. In order to get an accurate set of parameters for a Spring MVC application, you must also parse all of the model classes so that you can produce valid values for autobinding. 

For basic JSPs, the pages themselves contain all of the data, including the file path, url, and any parameters.

For your new implementation, you'll need to identify the source of each data point, write parsers to extract it, and then marshal the data into `Endpoint` implementations.

`AbstractEndpoint` defines an implementation for getCSVLine and one for compareTo. The getCSVLine method is just used for printing output in the command line version of the HAM engine, so it makes sense to override this behavior to make it useful for your framework.

# Stream Parsing and State Machines

The ThreadFix HAM engine contains various helper classes for dealing with stream parsing. 

```java
public interface EventBasedTokenizer {
  
    boolean shouldContinue();
  
    void processToken(int type, int lineNumber, String stringValue);

}
```

Most parsers will implement this interface. The `type` argument of `processToken` is used for symbols. `stringValue` is either `null` or the value of a token. You can use code like the following to interact with the arguments to `processToken`.

```java
if (type == ':') {
  // react to a ':' in the code
} else if ("class".equals(stringValue)) {
  // mark that you are entering a class definition
  int classStartingLineNumber = lineNumber
}
```

To extract meaningful information from the code, you will need to track state. There is usually no need to implement the entire compiler for the target language, just enough to extract the information necessary to produce `Endpoint` objects. A language guide with state machines can be very useful here, but you can often skip or short-circuit parts of the language that are unnecessary. For instance, the Spring MVC support ignores the content of method bodies while parsing Entities. Counting curly braces allows you to determine when you are done with a method, like so:

```java
int currentCurlyBraceCount = 0, methodStartCurlyBraceCount = 0;
boolean startingMethod = false, inMethodBody = false;

public void processToken(int type, int lineNumber, String stringValue) {

  if (type == '{') {
    currentCurlyBraceCount += 1;
  } else if (type == '}') {
    currentCurlyBraceCount -= 1;
  }

  if (startingMethod && type == '{') { // startingMethod would be filled in
    // record the brace level so we know where we started
    methodStartCurlyBraceCount = currentCurlyBraceCount - 1;
    inMethodBody = true;
  }

  // if we're in the method and also at the matching end curly brace
  if (inMethodBody && currentCurlyBraceCount == methodStartCurlyBraceCount) {
    inMethodBody = false;
  }
}
```

If this program were to parse itself, the curly brace in single quotes ('{') would not cause `type == '{'` to be true. `type` for `'{'` is `'` (39) and stringValue would be `{`. This is important because it means that the curly brace level counting works in the code above.


# Example HAM: Spring MVC

This section will explain the existing Spring MVC integration pieces so that the reader can gain a better understanding of the types of parsing required to create HAM integration. All of the referenced files are available in the code repository.

##
 