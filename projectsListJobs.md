# List Jobs

This task allows you to list all jobs of a project.

The task can be launched with the command ```gradle projectsListJobs```.

### Configuration

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you are ready to go.
```
saagie {
    server {...}
    project {
      id = '...' 
    }
    ...
}
```

#### Properties explanation
* **id** *(mandatory)*
    - The id of the project.
    - type: **string**

The name of the job that will be created.
type: string
default: Generic Job Name


### Configuration Examples
```
saagie {
    server {
        url = https://saagie-beta.prod.saagie.io/
        login = 'my-login'
        password = 'my-password'
        environment = 4
    }
    project {
      id = 'e1a67e39-ede6-4845-85b7-9bc683cc928d' 
    }
}
```

### Response Payload Example
```
[
  {
    "id" : 5d0b75ad-ecbf-4699-b2ca-7b8a5983a8e8,
    "name" : "My Job Name",
    "description" : "Description..",
    "technology: {
      "id": "13522063-c18b-4ecd-b61f-3bae1e0ad93c",
      "label": "Python"
    }
  },
 {
    "id" : 5d0b75ad-ecbf-4699-b2ca-7b8a5983a8e7,
    "name" : "My Job Name",
    "description" : "Description..",
    "technology: {
      "id": "13522063-c18b-4ecd-b61f-3bae1e0ad93c",
      "label": "Python"
    }
  }
]
```