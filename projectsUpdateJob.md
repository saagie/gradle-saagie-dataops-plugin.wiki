# Update job

This task allows you to update a existing job in a project

The task can be launched with the command ```gradle projectsUpdateJob```.

### Configuration

The configuration job allows to update a job.

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to fill the jobs list which will be created.
```
saagie {
    server {...}

    project {
      id = <project_uid> 
    }

    job {
          id = <job_uid>
          name = <job_name>
          description = <job_description>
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

* **id** *(mandatory)*
    - The unique id of the job that will be updated.
    - type: **string**

* **name** *(optional)*
    - The name of the job that will be updated.
    - type: **string**

* **description** *(optional)*
    - Job's description.
    - type: **string**

* **isScheduled** *(optional)*
    - enable/disable scheduling on a job
    - type: **boolean**
    - default: false

* **cronScheduling** *(mandatory if isScheduled is true)*
    - cron string for scheduling
    - type: **string**

* **alerting / emails** *(optional)*
    - array of emails to be notified
    - type: **array of string**
    - accepted values: REQUESTED, QUEUED, RUNNING, FAILED, KILLED, KILLING, SUCCEEDED

* **alerting / statusList** *(optional)*
    - Array of status to be notified
    - type: **array of string**
    - accepted values: REQUESTED, QUEUED, RUNNING, FAILED, KILLED, KILLING, SUCCEEDED 

* **releaseNote** *(optional)*
    - Job's release note.
    - type: **string**

* **packageInfo / name** *(optional)*
    - The archive file name. If ```target``` property is set, it will be used as path to this archive.
    - type: **string**

* **commandLine** *(optional)*
    - commandLine to launch the job
    - type: **string**

* **runtimeVersion** *(optional)*
    - version of the technology to use
    - type: **string**

* **dockerInfo / Image** *(optional)*
    - image name/url image of the docker image
    - type: **string**

* **dockerInfo / login** *(optional)*
    - login of the docker registry
    - type: **string**

* **dockerInfo / password** *(optional)*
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
          id= "500c0ac9-3d87-413d-b563-d2c06c0d9524"
          name = "My Job"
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