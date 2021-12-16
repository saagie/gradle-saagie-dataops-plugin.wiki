# List linears Pipelines

>**NOTE**
>
>If your product's version of Saagie has been upgraded with `Graph Pipelines` major feature, this task allows you to list only pipelines still in linear form and haven't been upgraded to a graph pipeline.
>
>Otherwise, if you're still on not updated version, you can always use this task like before.

This task allows you to list all linears pipelines of a project.

The task can be launched with the command ```gradle projectsListPipelines```.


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
    "name" : "My First Pipeline",
    "description" : "First Hello pipeline..",
    "versions":[
      {
        "number":1,
         "creationDate":"2021-12-25T00:00:00.129Z",
         "releaseNote":"pipeline version",
         "jobs":[{"id":"ea7c1af5-731d-40ec-8637-ffd80a53b7d5"},{"id":"f563de2a-838d-44da-8043-596a996c06bd"}],
         "isCurrent":true,
         "isMajor":false,
         "creator":"heron"
      }
    ]
    "isScheduled":false,
    "cronScheduling":null,
    "scheduleStatus":null,
    "alerting":null
  },
 {
    "id" : d87950fc-9b7f-47e3-8a95-3db4529110ee,
    "name" : "My Second Pipeline",
    "description" : "Description..",
    "versions":[
      {
        "number":1,
         "creationDate":"2021-12-25T00:00:00.129Z",
         "releaseNote":"test version",
         "jobs":[{"id":"f563de2a-838d-44da-8043-596a996c06bd"},{"id":"ea7c1af5-731d-40ec-8637-ffd80a53b7d5"}],
         "isCurrent":true,
         "isMajor":false,
         "creator":"heron"
      }
    ]
    "isScheduled":false,
    "cronScheduling":null,
    "scheduleStatus":null,
    "alerting":null
  }
]
```