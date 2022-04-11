# List Pipelines

>**NOTE**
>
>This task is only available if your product's version of Saagie has been upgraded with `Graph Pipelines` major feature.
>
>If it's not the case, use the task `projectsListPipelines` instead.

This task allows you to list all pipelines of a project in graph format.

The task can be launched with the command ```gradle projectsListGraphPipelines```.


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
    "name" : "My alone Pipeline",
    "description" : "First Hello pipeline...",
    "executionVariables" : "total=7\ntotal_months=hello",
    "hasExecutionVariablesEnabled":true,
    "versions":[
      {
        "number":1,
         "creationDate":"2021-12-25T00:00:00.129Z",
         "releaseNote":"pipeline version",
          "graph":{
            "jobNodes":[
              {
                "id":"713c1960-5dc4-11ec-b89a-191fcd026052",
                "job":{
                  "id":"f563de2a-838d-44da-8043-596a996c06bd"
                },
                "nextNodes":[],
                "position":{"x":1026.0,"y":414.0}
              },
              {
                "id":"702244f0-5dc4-11ec-b89a-191fcd026052",
                "job":{
                  "id":"ea7c1af5-731d-40ec-8637-ffd80a53b7d5"
                },
                "nextNodes":["713c1960-5dc4-11ec-b89a-191fcd026052"],
                "position":{"x":754.0,"y":414.0}
              }
            ],
            "conditionNodes":[]
          },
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
