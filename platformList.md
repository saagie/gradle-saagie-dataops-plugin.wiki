# List Platforms

This task allows you to list all platforms 

The task can be launched with the command ```gradle platformList```.

### Configuration

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you are ready to go.
```
saagie {
    server {
        url = <platform_url>
        login = <login>
        password = <password>
        proxyHost = <proxy_host>
        proxyPort = <proxy_port>
        acceptSelfSigned = <accept_self_signed>
        jwt = true
        realm = <realm>
    }
    ...
}
```

```jwt``` is mandatory and must be set to true for this call.
```realm``` is also mandatory it's the first part of the url : ex: saagie for https://saagie-beta.prod.saagie.io/

### Configuration Examples
```
saagie {
    server {
        url = https://saagie-beta.prod.saagie.io/
        login = 'my-login'
        password = 'my-password'
        jwt = true
        realm = saagie

    }
}
```

### Response Payload Example
```
[
  {
    "id" :4,
    "name" : "Dev"
  },
  {
    "id" :5,
    "name" : "QA"

  },
 {
    "id" :10,
    "name" : "prod"
  }
]
```