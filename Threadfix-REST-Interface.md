Describes the ThreadFix REST interface

#  Introduction 

The ThreadFix REST interface includes a subset of the full ThreadFix functionality intended to allow scripting of some simple tasks. It uses Jackson serialization to return JSON representations of ThreadFix objects. It does not use HTTP verbs such as PUT and DELETE like some REST interfaces, instead using the URL to communicate the desired action.

This interface is still under development and may change at any time.

The REST methods return either an error message or a JSON representation of a relevant object or array of relevant objects.

We would love to hear any feedback!

#  Methods 

All of these paths are meant to be added to your ThreadFix installation path. For instance, with an installation at

[http://localhost:8080/threadfix/] (http://localhost:8080/threadfix/)

the path for the Team index is at

[http://localhost:8080/threadfix/rest/teams/] (http://localhost:8080/threadfix/rest/teams/)

Also, it is important to remember to:
 1. Add the Accept=application/json header to each request
 2. Add your API Key as a parameter to every request. API Keys are generated in config/API Keys
 3. Add any files as Multipart files

See also: [CommandLineInterface] (Command-Line-Interface)

## Library

The threadfix-cli module contains a developer-friendly API in the class ThreadFixRestClient. We will put this artifact in Maven soon, but for now the only way to get it is to compile from source. Assuming Git and Maven are installed, this can be accomplished with the following steps:

```
git clone https://github.com/denimgroup/threadfix
cd threadfix
mvn clean install
```

The resulting JAR will be in the folder threadfix-cli/target. Add the JAR to your classpath and get an instance of the client using the `ThreadFixRestClientImpl(String url, String apiKey)` constructor. All of the methods return RestResponse<T> objects, which contain:

* A boolean success field
* A String message field containing the error message if there is one
* A T object field containing the target object if the call succeeded. For instance, the search application method would be of type RestResponse<Application> and the object field would be of type Application.

##  Method Matrix 

| Plugin  | Uploaded       | Size | Compatible Version | Compatible Version | 
| :------------- |:-------------| :-----------------| :----| :-----------------|
| Method Name | HTTP Method | Path | POST Parameters | Returns |
| Team Index | GET|  /rest/teams/ | |Array of active Teams |
| New Team | POST | /rest/teams/new | name | Newly created Team with the supplied name |
| Team Detail | GET | /rest/teams/{team ID} | | Requested Team |
| New Application | POST | /rest/teams/{team ID}/applications/new | name, url | New Application with the supplied Team, Name, and URL |
| Application Detail | GET | /rest/teams/{team ID}/applications/{app ID} | | Requested Application |
| Upload Scan | POST | /rest/teams/{team ID}/applications/{app ID} | channelId (ID of the Application Channel), file | Scan generated from parsing the given file in the channel |
| Add Channel | POST | /rest/teams/{team ID}/applications/{app ID}/addChannel | channelName (Channel Type name) | The resulting Application Channel Object (adds a Channel to an Application) |
| Set WAF | POST | /rest/teams/{team ID}/applications/{app ID}/setWaf | wafId | Returns the WAF. Sets the WAF of the specified Application.|
| WAF Index | GET | /rest/wafs/ | | Array of existing WAFs |
| New WAF | POST | /rest/wafs/new | name, type (WAF type name) | New WAF with the given name and WAF type |
| WAF Detail | GET | /rest/wafs/{WAF ID} | | Requested WAF |
| Get WAF Rules | GET | /rest/wafs/{WAF ID}/rules | | Array of WAF Rules for requested WAF |
| Upload WAF Log | POST | /rest/wafs/{WAF ID}/uploadLog | file | List of parsed Security Events from Log |
| Add Manual Finding | POST | /rest/teams/{teamId}/applications/{appId}/addFinding | isStatic, vulnType, severity, nativeId, parameter, filePath, column, lineText, lineNumber, fullUrl, path | JSON for the new Finding |

##  Bypass the self-signed SSL ThreadFix certificate 

The ThreadFix SSL certificate is a problem for the standard TrustManagers used by the Apache Commons HttpClient. Here's an example TrustManager / TrustFactory pair that will allow access to the ThreadFix REST interface despite the self-signed certificate.

A better solution would be to add the ThreadFix certificate to a legitimate TrustManager.

```
public class AcceptAllTrustManager implements X509TrustManager {
    public void checkClientTrusted(X509Certificate[] chain, String authType) throws CertificateException {}
    public void checkServerTrusted(X509Certificate[] chain, String authType) throws CertificateException {}
    public X509Certificate[] getAcceptedIssuers() { return null; }
}

public class AcceptAllTrustFactory implements ProtocolSocketFactory {

  private SSLContext sslContext = null;

  private SSLContext createAcceptAllSSLContext() {
    try {
      AcceptAllTrustManager acceptAllTrustManager = new AcceptAllTrustManager();
      SSLContext context = SSLContext.getInstance("TLS");
      context.init(null,
          new AcceptAllTrustManager[] { acceptAllTrustManager },
          null);
      return context;
    } catch (KeyManagementException e) {
      e.printStackTrace();
    } catch (NoSuchAlgorithmException e) {
      e.printStackTrace();
    }
    return null;
  }

    private SSLContext getSSLContext() {
        if(this.sslContext == null) {
            this.sslContext = createAcceptAllSSLContext();
        }

        return this.sslContext;
    }

    public Socket createSocket(String host, int port, InetAddress clientHost, int clientPort) throws IOException {
        return getSSLContext().getSocketFactory().createSocket(host, port, clientHost, clientPort);
    }

    public Socket createSocket(final String host, final int port, final InetAddress localAddress, 
                        final int localPort, final HttpConnectionParams params) throws IOException {
        if(params == null) {
            throw new IllegalArgumentException("Parameters may not be null");
        }

        int timeout = params.getConnectionTimeout();
        SocketFactory socketFactory = getSSLContext().getSocketFactory();

        if(timeout == 0) {
            return socketFactory.createSocket(host, port, localAddress, localPort);
        }

        else {
            Socket socket = socketFactory.createSocket();
            SocketAddress localAddr = new InetSocketAddress(localAddress, localPort);
            SocketAddress remoteAddr = new InetSocketAddress(host, port);
            socket.bind(localAddr);
            socket.connect(remoteAddr, timeout);
            return socket;
        }
    }

    public Socket createSocket(String host, int port) throws IOException {
        return getSSLContext().getSocketFactory().createSocket(host, port);
    }

    public Socket createSocket(Socket socket, String host, int port, boolean autoClose) throws IOException {
        return getSSLContext().getSocketFactory().createSocket(socket, host, port, autoClose);
    }
}
```

##  Retrieve a list of active Organizations 

This code makes a REST request, parses a JSON array from the response, and then iterates through the array, printing the names.
These examples are in Java but the interface should be easy to use in any language with HTTP and JSON support.

```
package com.denimgroup.threadfix.webservices.tests;

import java.io.IOException;
import java.io.InputStream;

import org.apache.commons.httpclient.HttpClient;
import org.apache.commons.httpclient.HttpException;
import org.apache.commons.httpclient.methods.GetMethod;
import org.apache.commons.io.IOUtils;
import org.json.JSONArray;
import org.json.JSONException;
import org.json.JSONObject;

/**
 * This is a simple class to demonstrate basic JSON functionality.
 * @author mcollins
 *
 */
public class RestTest {


  // Replace with your generated key
  public static final String API_KEY = "QRUusnkGqKE6zAlGwsFVHcxPWW8qlfPpwcaLmXBo6gCA";
  
  public static void main(String[] args) {
    String teamsUrl = "http://localhost:8080/threadfix/rest/teams/?apiKey=" + API_KEY;
    
    JSONArray teams = null;
    
    try {
      teams = new JSONArray(httpGet(teamsUrl));
      
      if (teams != null) {
        System.out.println("ThreadFix has " + teams.length() + " teams.");
        
        for (int index = 0; index < teams.length(); index++) {
          JSONObject team = teams.getJSONObject(index);
          System.out.println("Team " + index + ": "+ team.getString("name"));
        }
      }

    } catch (JSONException e) {
      e.printStackTrace();
    }
  }
  
  public String httpGet(String urlStr) {
    
    Protocol.registerProtocol("https", new Protocol("https", new AcceptAllTrustFactory(), 443));
    GetMethod get = new GetMethod(urlStr);
    
    get.setRequestHeader("Accept", "application/json");
    
    HttpClient client = new HttpClient();
    try {
      int status = client.executeMethod(get);
      if (status != 200) {
        System.err.println("Status was not 200.");
      }
      
      InputStream responseStream = get.getResponseBodyAsStream();
      
      if (responseStream != null) {
        return IOUtils.toString(responseStream);
      }
    } catch (HttpException e) {
      e.printStackTrace();
    } catch (IOException e) {
      e.printStackTrace();
    }
    return "There was an error and the GET request was not finished.";
  }
  
}
```

##  Upload a Scan 

This function takes an Application Channel ID, Team ID, Application ID, 
and a scan file, uploads the scan, and prints the number of Findings ThreadFix parsed.

```
package com.denimgroup.threadfix.webservices.tests;

import java.io.File;
import java.io.FileNotFoundException;
import java.io.IOException;
import java.io.InputStream;

import org.apache.commons.httpclient.HttpClient;
import org.apache.commons.httpclient.HttpException;
import org.apache.commons.httpclient.methods.PostMethod;
import org.apache.commons.httpclient.methods.multipart.FilePart;
import org.apache.commons.httpclient.methods.multipart.MultipartRequestEntity;
import org.apache.commons.httpclient.methods.multipart.Part;
import org.apache.commons.httpclient.methods.multipart.StringPart;
import org.apache.commons.io.IOUtils;
import org.json.JSONArray;
import org.json.JSONException;
import org.json.JSONObject;

public class RestTest2 {

  // Replace with your generated key
  public static final String API_KEY = "QRUusnkGqKE6zAlGwsFVHcxPWW8qlfPpwcaLmXBo6gCA";

  public static void main(String[] args) {
    File scanFile = new File("scan.xml");
    JSONObject scan = uploadScan(1, 2, 2, scanFile);
    
    try {
      JSONArray findings = scan.getJSONArray("findings");
      System.out.println("The scan produced " + findings.length() + " findings.");
    } catch (JSONException e) {
      e.printStackTrace();
    }
  }

  public static JSONObject uploadScan(int teamId, int applicationId, 
      int applicationChannelId, File scanFile) {
    String url = "http://localhost/threadfix/rest/teams/" + teamId
        + "/applications/" + applicationId + "/upload";
    String response = httpPostFile(url, scanFile, 
        new String[] { "apiKey", "channelId" },
        new String[] { API_KEY, String.valueOf(applicationChannelId) });
    
    try {
      return new JSONObject(response);
    } catch (JSONException e) {
      e.printStackTrace();
      return null;
    }
  }

  public String httpPostFile(String request, File file, String[] paramNames,
      String[] paramVals) {
    
    Protocol.registerProtocol("https", new Protocol("https", new AcceptAllTrustFactory(), 443));

    PostMethod filePost = new PostMethod(request);
    
    filePost.setRequestHeader("Accept", "application/json");
    
    try {
      Part[] parts = new Part[paramNames.length + 1];
      parts[paramNames.length] = new FilePart("file", file);

      for (int i = 0; i < paramNames.length; i++) {
        parts[i] = new StringPart(paramNames[i], paramVals[i]);
      }

      filePost.setRequestEntity(new MultipartRequestEntity(parts,
          filePost.getParams()));
      
      filePost.setContentChunked(true);
      HttpClient client = new HttpClient();
      int status = client.executeMethod(filePost);
      if (status != 200) {
        System.err.println("Status was not 200.");
      }
      
      InputStream responseStream = filePost.getResponseBodyAsStream();
      
      if (responseStream != null) {
        return IOUtils.toString(responseStream);
      }

    } catch (FileNotFoundException e1) {
      e1.printStackTrace();
    } catch (HttpException e) {
      e.printStackTrace();
    } catch (IOException e) {
      e.printStackTrace();
    }

    return "There was an error and the POST request was not finished.";
  }

}

```

##  HTTP Post 

If you don't want to upload a file, this method is simpler than httpPostFile above.

```
public String httpPost(String request, String[] paramNames,
    String[] paramVals) {
  
  Protocol.registerProtocol("https", new Protocol("https", new AcceptAllTrustFactory(), 443));

  PostMethod post = new PostMethod(request);
  
  post.setRequestHeader("Accept", "application/json");
  
  try {
    for (int i = 0; i < paramNames.length; i++) {
      post.addParameter(paramNames[i], paramVals[i]);
    }
    
    HttpClient client = new HttpClient();
    int status = client.executeMethod(post);
    if (status != 200) {
      System.err.println("Status was not 200.");
    }
    
    InputStream responseStream = post.getResponseBodyAsStream();
    
    if (responseStream != null) {
      return IOUtils.toString(responseStream);
    }

  } catch (FileNotFoundException e1) {
    e1.printStackTrace();
  } catch (HttpException e) {
    e.printStackTrace();
  } catch (IOException e) {
    e.printStackTrace();
  }

  return "There was an error and the POST request was not finished.";
}
```

----
## If you're interested in another topic, here are some links:   

  * Supported Threadfix [Dynamic Scanners] (https://github.com/denimgroup/threadfix/wiki/Dynamic-Scanners), [Static Scanners] (https://github.com/denimgroup/threadfix/wiki/Static-Scanners), [Remote Providers] (https://github.com/denimgroup/threadfix/wiki/Remote-Providers)
  * Supported Threadfix [Software Defect Trackers] (https://github.com/denimgroup/threadfix/wiki/Software-Defect-Trackers)
  * Supported Threadfix [WAF Types] (https://github.com/denimgroup/threadfix/wiki/WAF-Types)
  * ThreadFix Plugins: [Zap Plugin](Zap-Plugin), [Burp Plugin] (Burp-Plugin), [Eclipse IDE Plugin] (Eclipse-IDE-Plugin), [IntelliJ IDEA Plugin] (IntelliJ-IDEA-Plugin)   
  * Threadfix [Vulnerability Merging] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Merging)
  * Threadfix [Vulnerability Format] (https://github.com/denimgroup/threadfix/wiki/Vulnerability-Format)