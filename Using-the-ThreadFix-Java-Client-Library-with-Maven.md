[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

# Maven Central Repository

As of ThreadFix 2.2.0, the team at Denim Group has begun hosting select child-modules of the ThreadFix project for access on the Maven Central Repository. Below is a guide of how to access these dependencies, and an example use case. 

For further reference, the Maven Central Repository website has a list of currently hosted dependencies, including versioning, and can be found at [The Central Repository](http://search.maven.org/).

## Adding Dependencies to 'pom.xml'

By adding ThreadFix dependencies to the 'pom.xml' file of your project, you are including ThreadFix classes into your class-path, which can be used for interfacing your web-application with your ThreadFix installation. 

Below is an example of how to add the 'threadfix-cli' dependency to your 'pom.xml' file. In this particular example, the 'threadfix-cli' dependency depends on the the 'threadfix-entities' dependency, which is also hosted in the Maven Central Repository. However, Maven is smart and will automatically pull the 'threadfix-entities' module, so you only need to add the 'threadfix-cli' dependency. 

    <build>
      ...
      <dependencies>
        ...
        <dependency>
          <groupId>com.denimgroup.threadfix</groupId>
          <artifactId>threadfix-cli</artifactId>
          <version>2.2.0</version>
        </dependency>
        ...
      </dependencies>
      ...
    </build>

After you have added this into your 'pom.xml' file, you can begin working with 'threadfix-cli' classes in your project.

## Example - Using the ThreadFix CLI Dependency

Below is an example of how you could use the 'threadfix-cli' classes in your project.

    import com.denimgroup.threadfix.data.entities.Organization;
    import com.denimgroup.threadfix.remote.ThreadFixRestClientImpl;
    import com.denimgroup.threadfix.remote.response.RestResponse;

    import java.util.Arrays;

    public class Main {

        public static void main(String[] args) {
            ThreadFixRestClientImpl client =
                    new ThreadFixRestClientImpl("<ThreadFix URL>","<API Key>");


            RestResponse<Organization[]> allTeams = client.getAllTeams();

            System.out.println(Arrays.asList(allTeams.object));
        }

    }

The above code will output all team objects that exist in the ThreadFix installation your specified in the 'ThreadFixRestClientImpl' method.

For more information on the ThreadFix CLI, consult the wiki page [ThreadFix CLI](https://github.com/denimgroup/threadfix/wiki/Command-Line-Interface) and feel free to browse the source-code [ThreadFix CLI Source](https://github.com/denimgroup/threadfix/tree/master/threadfix-cli).