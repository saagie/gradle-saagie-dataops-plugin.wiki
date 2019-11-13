# List Security Group

This task allows you to list all groups for the user.

The task can be launched with the command ```gradle groupList```.

### Configuration

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you are ready to go.
```
saagie {
    server {...}
}
```

#### Properties explanation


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
     "id":"39510510-7262-459d-83c2-8e5d2e8bbdd8",
     "name":"admingrp"
     
  },
  {
    "id":"a8a76a2a-f6cc-4271-aeea-445d06aa3396",
    "name":"opsgrp"
  }
]
```