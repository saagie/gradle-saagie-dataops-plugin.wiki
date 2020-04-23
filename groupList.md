# List Security Group

This task allows you to list all groups for the user.

The task can be launched with the command ```gradle groupList```.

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
        jwt = true | false
        environment = <platform_number>
    }
}
```
jwt is mandatory and must be set to true for this call.
environment is mandatory too.

### Configuration Examples
```
saagie {
    server {
        url = https://saagie-beta.prod.saagie.io/
        login = 'my-login'
        password = 'my-password'
        jwt = true
        environment = 3
    }
   
}
```

### Response Payload Example
```
[
  "saagie-sales",
  "hadoop_acl_admin",
  "saagie-service",
  "hadoop_admin"
]
```