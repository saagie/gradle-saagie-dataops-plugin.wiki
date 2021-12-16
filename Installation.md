# Prerequisites

This plugin is compatible with Gradle 5.1 to 6.x (not compatible with Gradle 7.0+)

# Configuration

Setup the initial saagie server object with the required connection and authentication options to interact with saagie instance. 

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you are ready to go.
```
saagie {
    server {
        url = <platform_url>
        login = <login>
        realm = <realm>
        password = <password>
        proxyHost = <proxy_host>
        proxyPort = <proxy_port>
        acceptSelfSigned = <accept_self_signed>
        jwt = true
        timeout = 60
    }
    ...
}
```

#### Properties explanation

* **url** *(mandatory)*
    - The URL for your Saagie instance.
    - type: **string**

* **login** *(mandatory)*
    - The username used to login to Saagie UI.
    - type: **string**

* **realm** *(mandatory)*
    - The realm used to login to Saagie UI.
    - type: **string**

* **proxyHost** *(optional)*
    - If proxy server is required to access , provide host of proxy.
    - type: **string**

* **proxyPort** *(optional)*
    - If proxy server is required to access , provide host of proxy.
    - type: **string**

* **acceptSelfSigned** *(optional)*
    - If self signed certs are used on your Saagie instance then set this parameter to true.
    - type: **boolean**

* **jwt** *(optional)*
    - If Saagie instance is hosted on public cloud set this to true. 
    - type: **boolean**

* **timeout** *(optional)*
    - Value in secs before the connection is times out.  
    - type: **integer**