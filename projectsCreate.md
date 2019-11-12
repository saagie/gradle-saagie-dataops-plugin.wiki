# Create project

This task allows you to create a brand new project

The task can be launched with the command ```gradle projectsCreate```.

### Configuration

The configuration allows to create a new project.

#### Configuration object

Once your ```saagie``` object is available on your platform with the ```server``` correctly set up,
you need to fill the project details. 
```
saagie {
    server {...}

    project {
          name = <project_name>
          description = <project_description>
          technologyByCategory = [ {
            category= <>
            statusList= [<status1>,<status2>,...]
          } ]
        }
    
}
```

#### Properties explanation

* **name** *(mandatory)*
    - The name of the job that will be created.
    - type: **string**

* **description** *(optional)*
    - The description of the project that will be created.
    - type: **string**

* **technologyByCategory** *(mandatory)*
      List of 
    - category: 
    - The category for the processing.
    - type: **string**
    - default: Processing
    - accepted values: "Extraction, "Processing", "Smart App"

    - technology uid List.

* **category** *(mandatory)*

* **description**
    - Job's description.
    - type: **string**

* **isScheduled**
    - enable/disable scheduling on a job
    - type: **boolean**
    - default: false

* **cronScheduling** *(mandatory if isScheduled is true)*
    - cron string for scheduling
    - type: **string**

* **alerting / emails** 
    - array of emails to be notified
    - type: **array of string**

* **alerting / statusList** 
    - Array of status to be notified
    - type: **array of string**
    - accepted values: REQUESTED, QUEUED, RUNNING, FAILED, KILLED, KILLING, SUCCEEDED 

* **releaseNote**
    - Job's release note.
    - type: **string**

* **packageInfo / name**
    - The package file name. It will be used as path to upload this package.
    - type: **string**

* **commandLine**
    - commandLine to launch the job
    - type: **string**

* **runtimeVersion** *(mandatory)*
    - version of the technology to use
    - type: **string**

* **dockerInfo / Image**
    - image name/url image of the docker image
    - type: **string**

* **dockerInfo / login**
    - login of the docker registry
    - type: **string**

* **dockerInfo / password**
    - password of the docker registry
    - type: **string**

### Examples

#### Python
```saagie {
    server {...}

    project {
      id = "e1a67e39-ede6-4845-85b7-9bc683cc928d" 
    }

    job {
          name = "My Job"
          description = "my description
          category = "Processing"
          technology = "13522063-c18b-4ecd-b61f-3bae1e0ad93c"
          isScheduled = false
        }
     
   
}
```

### Response Payload Example
```
{
 "job": {
    "id" : "500c0ac9-3d87-413d-b563-d2c06c0d9524"
  }
}
```