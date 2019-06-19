# List Projects

This task allows you to list all projects on the environment

The task can be launched with the command ```gradle projectsList```.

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
        environment = <platform_id>
        proxyHost = <proxy_host>
        proxyPort = <proxy_port>
        acceptSelfSigned = <accept_self_signed>
    }
    ...
}
```

### Configuration Examples
```
saagie {
    server {
        url = https://saagie-beta.prod.saagie.io/
        login = 'my-login'
        password = 'my-password'
        environment = 4
    }
}
```

### Response Payload Example
```
[
  {
    "id" :4,
    "name" : "Dev",
    "description" : "Description..",
    "technologies: ["python","r","docker"]
  },
  {
    "id" :5,
    "name" : "QA",
    "description" : "Description..",
    "technologies: ["python","r","docker"]
  },
 {
    "id" :10,
    "name" : "prod",
    "description" : "Description..",
    "technologies: ["python","r","docker"]
  }
]
```