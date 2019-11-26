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
        jwt = true
    }
}
```
jwt is mandatory and must be set to true for this call.

### Configuration Examples
```
saagie {
    server {
        url = https://saagie-beta.prod.saagie.io/
        login = 'my-login'
        password = 'my-password'
        jwt = true
    }
   
}
```

### Response Payload Example
```
[
  {
     "name":"admingrp"
     
  },
  {
    "name":"opsgrp"
  }
]
```