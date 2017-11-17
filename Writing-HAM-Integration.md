[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

# Introduction

This guide describes the process of writing new integration for ThreadFix's HAM system. The guide still needs more work, and feedback would be much appreciated.

# What is HAM?

HAM stands for Hybrid Analysis Mapping. ThreadFix uses HAM to match static and dynamic scanner results by parsing source code. Matching static file paths and dynamic URL paths without source information can be impossible when the application uses a framework like Spring MVC. The goal of parsing source is to create mappings from static files to dynamic paths so that results from Spring MVC and other higher-level frameworks can be reliably merged. This article contains information about the HAM data structures and how to parse them from source.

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
    
  boolean matchesLineNumber(int lineNumber);

  // rest omitted for brevity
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

## FrameworkChecker

Since Java and JSP both use web.xml, they share a `FrameworkChecker` implementation. The class is given below and will be explained in more detail below.

``` java
package com.denimgroup.threadfix.framework.engine.framework;

// imports omitted

public class JavaAndJspFrameworkChecker extends FrameworkChecker {

    @Nonnull
    @Override
    @SuppressWarnings("unchecked")
    public FrameworkType check(@Nonnull ProjectDirectory directory) {

        FrameworkType frameworkType = FrameworkType.NONE;

        File webXML = directory.findWebXML();
        if (webXML != null && webXML.exists()) {
            ServletMappings mappings = WebXMLParser.getServletMappings(webXML, directory);

            if (mappings != null) {
                frameworkType = mappings.guessApplicationType();
            }
        }

        if (frameworkType != FrameworkType.SPRING_MVC) {
            Collection<File> files = FileUtils.listFiles(directory.getDirectory(),
                    new FileExtensionFileFilter("java"), TrueFileFilter.INSTANCE);

            for (File file : files) {
                if (SpringJavaConfigurationChecker.checkJavaFile(file)) {
                    frameworkType = FrameworkType.SPRING_MVC;
                    break;
                }
            }
        }

        return frameworkType;
    }
}
```

There's a lot going on here! Let's break it down. Here's the first part.

### Checking web.xml

```java
        File webXML = directory.findWebXML();
        if (webXML != null && webXML.exists()) {
            ServletMappings mappings = WebXMLParser.getServletMappings(webXML, directory);

            if (mappings != null) {
                frameworkType = mappings.guessApplicationType();
            }
        }
```

This section looks for web.xml, parses out the servlet mappings, then looks inside for the Spring `DispatcherServlet`. If web.xml did not contain `DispatcherServlet`, it will return `FrameworkType.JSP`, the default for projects with web.xml. Let's take a look at ServletMappings for more details.

``` java 
package com.denimgroup.threadfix.framework.engine.framework;

// imports omitted

public class ServletMappings {
        // other methods omitted

	@Nonnull
        public FrameworkType guessApplicationType() {
		// Since we're only looking at two types of applications, this logic is pretty simple
		// In a full-blown implementation, this method would be able to return lots of other types too.
		FrameworkType frameworkType = FrameworkType.JSP;
		
        	log.info("About to guess application type from web.xml.");

        	for (ClassMapping mapping : servlets) {
        	    if (SpringServletConfigurationChecker.checkServletConfig(projectDirectory, mapping, contextParams)) {
        	        frameworkType = FrameworkType.SPRING_MVC;
        	    }
        	}

		log.info("Determined that the framework type was " + frameworkType);
		return frameworkType;
	}
}
```

`SpringServletConfigurationChecker` checks Spring configuration in a few steps:

1. The servlet name must match `org.springframework.web.servlet.DispatcherServlet`, or the rest is ignored.
2. `contextConfigLocation` must be available as a `context-param` like the following:

```xml
	<context-param>
		<param-name>contextConfigLocation</param-name>
		<param-value>
			/WEB-INF/applicationContext*.xml
			/WEB-INF/security.xml
			classpath:/applicationContext-hibernate.xml
			classpath:/applicationContext-scheduling.xml
		</param-value>
	</context-param>
```

3. The files in the value must point to valid Spring XML configuration files. 
4. Since the ThreadFix Spring MVC HAM support only supports annotation-based Spring configuration, the XML must have a tag like the following:

```xml
	<!--
		Activates various annotations to be detected in bean classes:
		Spring's @Required and @Autowired, as well as JSR 250's @Resource.
	-->
	<context:annotation-config />
```

More details can be found in com.denimgroup.threadfix.framework.impl.spring.SpringServletConfigurationChecker.

If all of these steps fail, JSP will be returned from `ServletMappings.guessApplicationType()`. Then the second part of `JavaAndJspFrameworkChecker.check()` will execute.

### Annotation-based Spring configuration

Here's the code from `JavaAndJspFrameworkChecker`. 

```java
        if (frameworkType != FrameworkType.SPRING_MVC) {
            Collection<File> files = FileUtils.listFiles(directory.getDirectory(),
                    new FileExtensionFileFilter("java"), TrueFileFilter.INSTANCE);

            for (File file : files) {
                if (SpringJavaConfigurationChecker.checkJavaFile(file)) {
                    frameworkType = FrameworkType.SPRING_MVC;
                    break;
                }
            }
        }
```

This section gets all Java files, then parses them looking for Spring MVC annotation-based configuration. Here is SpringJavaConfigurationChecker.

``` java
package com.denimgroup.threadfix.framework.impl.spring;

// imports omitted

public class SpringJavaConfigurationChecker {

    public static boolean checkJavaFile(@Nonnull File file) {

        boolean result = false;

        // This won't work with, for example, a Spring Scala project w/ Scala configuration
        if (file.exists() && file.isFile() && file.getName().endsWith(".java")) {
            WebMvcChecker tokenizer = new WebMvcChecker();
            EventBasedTokenizerRunner.run(file, tokenizer);
            result = tokenizer.isWebMvc();
        }

        return result;
    }

    static class WebMvcChecker implements EventBasedTokenizer {

        boolean hasConfiguration = false, hasEnableWebMvc = false, hasExtends = false,
                isWebMvcConfigurationSupportSubclass = false,
                shouldContinue = true, arroba = false, beforeClass = true;

        public boolean isWebMvc() {
            return isWebMvcConfigurationSupportSubclass || (hasConfiguration && hasEnableWebMvc);
        }

        @Override
        public boolean shouldContinue() {
            return shouldContinue;
        }

        @Override
        public void processToken(int type, int lineNumber, String stringValue) {

            if (type == StreamTokenizer.TT_WORD) {
                switch (stringValue) {
                    case "Configuration": hasConfiguration = arroba; break;
                    case "EnableWebMvc":  hasEnableWebMvc  = arroba; break;
                    case "extends":       hasExtends       = true;   break;
                    case "class":         beforeClass      = false;  break;
                    case "WebMvcConfigurationSupport":
                        isWebMvcConfigurationSupportSubclass = hasExtends;
                        break;
                    default:
                }
                arroba = false;
            } else if (type == ARROBA) {
                arroba = true;
            } else if (type == OPEN_CURLY) {
                shouldContinue = beforeClass;
            }
        }
    }
}
```

`SpringJavaConfigurationChecker` uses an `EventBasedTokenizer` subclass and the `EventBasedTokenizerRunner` utility class to perform parsing on Java files. These two methods contain the interesting portions of the class:

```java
        @Override
        public void processToken(int type, int lineNumber, String stringValue) {

            if (type == StreamTokenizer.TT_WORD) {
                switch (stringValue) {
                    case "Configuration": hasConfiguration = arroba; break;
                    case "EnableWebMvc":  hasEnableWebMvc  = arroba; break;
                    case "extends":       hasExtends       = true;   break;
                    case "class":         beforeClass      = false;  break;
                    case "WebMvcConfigurationSupport":
                        isWebMvcConfigurationSupportSubclass = hasExtends;
                        break;
                    default:
                }
                arroba = false;
            } else if (type == ARROBA) {
                arroba = true;
            } else if (type == OPEN_CURLY) {
                shouldContinue = beforeClass;
            }
        }
```

In `processToken`, the if/else construction determines interaction based on the type argument. If the type is an at sign or arroba (`@`) then we have entered a Java annotation, so the state gets saved in a boolean. If the type is a token (`StreamTokenizer.TT_WORD`) then there is a little more variation. If the token is `Configuration` or `EnableWebMvc` and the last token was an `@`, we can set the booleans for those annotations to true. If we see the two tokens `extends` and `WebMvcConfigurationSupport` then the class is a subclass of `WebMvcConfigurationSupport` so we can set that boolean to true. Once we're past the `class` token it's invalid for `{` to appear until the class body, so if we see one then we have finished collecting all of the information that we need.

After we've gotten the annotations and subclasses, it's easy to tell whether or not the file is a valid Spring MVC annotation-based configuration file.

```java
        public boolean isWebMvc() {
            return isWebMvcConfigurationSupportSubclass || (hasConfiguration && hasEnableWebMvc);
        }
```

## Spring Controller Mappings

Spring MVC's Controllers contain most of the information that the HAM system needs. The parser weighs in at 382 lines as of this writing, so we'll focus on some parts and ignore others.

### Step 1: Parse Class-level Annotations

In Spring MVC, paths can be specified on the class level, method level, or both. Example controller below:

```java
@Controller
@RequestMapping("/drifts/{driftId}/pigs")
public class PigsController {

  @RequestMapping("/{pigId}")
  public String details(@PathVariable Integer pigId) {
    // code omitted
    return "detail";
  }

}
```

Spring allows some flexibility in its `@RequestMapping` annotation. The following controller is also valid:

```java
@Controller
@RequestMapping("/drifts/{driftId}/pigs/new")
public class PigsController {

  @RequestMapping
  public String setupForm() {
    // code omitted
    return "form";
  }

  @RequestMapping(method = RequestMethod.POST)
  public String processForm(@Valid @ModelAttribute Pig pig, BindingResult result) {
    // save results
    return "redirect:details/" + pig.getId();
  }
}
```

and this equivalent controller:

```java
@Controller
public class PigsController {

  @RequestMapping("/drifts/{driftId}/pigs/new")
  public String setupForm() {
    // code omitted
    return "form";
  }

  @RequestMapping(value = "/drifts/{driftId}/pigs/new", method = RequestMethod.POST)
  public String processForm(@Valid @ModelAttribute Pig pig, BindingResult result) {
    // save results
    return "redirect:details/" + pig.getId();
  }
}
```

Note the absent `@RequestMapping` annotation at the class level. Our parser must be able to handle all of these cases. Annotations at the class level must be saved so that the proper endpoints can be constructed once the whole controller is parsed. The strategy for getting URL routes is then:

1. Make sure the class has the `@Controller` annotation
2. Parse `@RequestMethod` annotations for the class and each method
3. Add the routes in the class-level annotation to each method-level annotation value

This gets us one value that we need for `Endpoint` objects. We know the source file name for the controllers too, so that's a second one. HTTP methods are simple to add, because they are also in the `@RequestMapping` annotations. We have access to line numbers as part of the `EventBasedTokenizer.processToken` signature, so we can also record that data when we detect the start and end of controller methods. What does that leave? 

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
    
  boolean matchesLineNumber(int lineNumber);

  // rest omitted for brevity
}
```

### Parsing Parameters

Having access to the complete set of parameters allows [advanced scanner integrations](Scanner-Plugins) as well as better static-dynamic matching. Spring MVC has several methods for obtaining parameters:

* `@RequestParam` variables: these are GET or POST parameters 
* `@PathVariable` variables: these appear in paths. `"drift/{driftId}/pigs/{pigId}"` has penId and pigId available
* `@ModelAttribute` or autobinding allows developers to bind parameters to model object automatically. ThreadFix HAM can easily identify [this vulnerability](http://blog.diniscruz.com/2011/07/two-security-vulnerabilities-in-spring.html) associated with autobinding

`@RequestParam` and `@PathVariable` are straightforward. The name of the HTTP parameter will either be the value field in the annotation or the name of the annotated variable if no value is given. `@ModelAttribute` parsing is much more complicated. Spring MVC can bind to any Java class, which means that the HAM parser must parse every class in the project. Binding occurs based on Java Bean naming conventions, so methods that start with `get` and `set` need to be parsed. In addition, nested binding is supported. Consider the following classes:

```java

public class Drift {
  public List<Pig> getPigs();
  public void setPigs(List<Pig> pigs);

  public String getName();
  public void setName(String name);
}

public class Pig {
  public Drift getDrift();
  public void setDrift(Drift drift);

  public String getName();
  public void setName(String name);
}

@Controller
@RequestMapping("/drifts/{driftId}/pigs/{pigId}/edit")
public class EditPigController {

  @Autowired
  PigService pigService;

  // allows the user to edit the pig's name
  @RequestMapping(method = RequestMethod.POST)
  public String saveEdits(@ModelAttribute Pig pig, BindingResult result) {
    // validation omitted

    pigService.save(pig);

    return "redirect:pigDetails/" + pig.getName();
  }
}
```

The intent of the `saveEdits` endpoint is to allow the user to edit the pig's name. This would use the HTTP parameter `name`. The list of _actual_ allowed HTTP parameters includes `drift.name`, `drift.pigs[2].name`, and other nested paths through the object graph. In order to automatically generate all of these parameters, we use the following algorithm:

1. Parse a list of fields with type information for each model type. Save all of this information in a map.
2. For each type, add to the corresponding list all the fields with types not in the map. These are simple parameters like `name` in the above example.
3. For types that are in the map, repeat step 2 but with the field name plus a `.` in front of the names. This will generate `drift.name` from the above example. Collection types are more difficult and language-dependent. For Spring MVC the convention is to add [0] to the end of collection types.
4. Repeat steps 2 and 3, skipping cycles (`drift.pigs[0].drift` would be skipped) until all paths have been processed.

Spring does have protection against autobinding arbitrary nested fields: [`WebDataBinder.setAllowedFields`](http://docs.spring.io/spring-framework/docs/2.5.x/api/org/springframework/web/bind/WebDataBinder.html). The HAM system must also parse `@InitBinder` methods to determine whether its generated lists are valid. The class that does this is the `SpringDataBinderParser`. Blacklists and whitelists are both allowed; taking the set difference or union with the generated parameter list will yield the actual list of allowed parameters.  

