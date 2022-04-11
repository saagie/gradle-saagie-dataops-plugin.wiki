# Create job

This task allows you to create a brand new job in a project

The task can be launched with the command ```gradle projectsCreateJob```.

### Configuration

The configuration job allows to create a job.

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to fill the job which will be created.
```
saagie {
    server {...}

    project {
      id = <project_uid> 
    }

    job {
        name = <job_name>
        alias = <job_alias>
        description = <job_description>
        category = <job_category>
        technology = <technology_uid>
        isScheduled = <scheduled_true_false>
        cronScheduling = <cron_string>
        alerting {
        emails= [<email1>,<email2>,...]
        statusList= [<status1>,<status2>,...]
        }
    }
     
    jobVersion {
      commandLine= <command_line>
      dockerInfo {
          image = <image_name/url>
          login = <registry_login>
          password = <registry_password>
      }
      releaseNote = <release_note>
      runtimeVersion = <technology_runtime _version>
      packageInfo {
        name= <archive_name>
      }
    }
}
```

#### Properties explanation

* **name** *(mandatory)*
    - The name of the job that will be created.
    - type: **string**

* **technology** *(mandatory)*
    - technology uid of the job to be created.
    - type: **string**

* **category** *(mandatory)*
    - The category where the job will be.
    - type: **string**
    - default: Processing
    - accepted values: "Extraction, "Processing", "Smart App"

* **alias**
    - A job alias that will be created to be used in your other jobs, to be combined with `execution variables` in a pipeline. The only characters allowed for aliases are: alphanumeric and underscore. An alias must be unique by project. If not set, it will be generated using the name.
    - type: **string**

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
          alias = "My_alias_on_Job"
          description = "my description
          category = "Processing"
          technology = "13522063-c18b-4ecd-b61f-3bae1e0ad93c"
          isScheduled = false
        }
     
    jobVersion {
      commandLine= "python {file} arg1 arg2"
      releaseNote = <release_note>
      runtimeVersion = "2.7"
      packageInfo {
        name= "example.py"
      }
    }
}
```

### Response Payload Example
```
{
 "job": {
    "id" : "500c0ac9-3d87-413d-b563-d2c06c0d9524",
    "name" : "My Job"
  }
}
```