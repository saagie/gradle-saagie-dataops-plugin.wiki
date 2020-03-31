# List Technologies

This task allows you to list all technologies of a project.

The task can be launched with the command ```gradle projectsListTechnologies```.

### Configuration

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you are ready to go.
```
saagie {
    server {...}
    project {
      id = <project_uid> 
    }
    ...
}
```

#### Properties explanation
* **id** *(mandatory)*
    - The id of the project. id  can be retrieved using the [ProjectList](https://github.com/saagie/gradle-saagie-dataops-plugin/wiki/projectsList)  gradle task.
    - type: **string**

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
     "id":"39510510-7262-459d-83c2-8e5d2e8bbdd8",
     "label":"Docker",
     "isAvailable":true
  },
  {
    "id":"a8a76a2a-f6cc-4271-aeea-445d06aa3396",
    "label":"Java/Scala",
    "isAvailable":true
  }, 
  {
    "id":"13522063-c18b-4ecd-b61f-3bae1e0ad93c",
    "label":"Python",
    "isAvailable":true
  },
  ...
]
```