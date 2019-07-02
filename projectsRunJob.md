# Run job

This task allows you to run an existing job.

The task can be launched with the command ```gradle projectsRunJob```.

### Configuration

The configuration job allows to run job.

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to fill the jobs list with ids of the ones to be run.
```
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
``````
saagie {
    server {...}

    project {
      id = <project_uid> 
    }

    job {
          id = <job_uid>
        }

}
```
```

You can start any type of job on the platform.

#### Properties explanation

* **id** *(mandatory)*
    - The unique id of the job that will be updated.
    - type: **string**

### Examples

#### Starting one job
```
saagie {
    server {...}

    project {
      id = "e1a67e39-ede6-4845-85b7-9bc683cc928d" 
    }

    job {
          id = "500c0ac9-3d87-413d-b563-d2c06c0d9524"
        }
}
```