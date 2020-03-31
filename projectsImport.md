# Import Artifacts ( Job, Pipeline Apps etc)

This task allows to import pipeline using the artifacts generated from Export pipeline. 

The task can be launched with the command ```gradle projectsImport```.

### Configuration

The configuration job allows to import pipeline.

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to fill the jobs list with ids of the ones to be run.

```
saagie {
    server {...}

    project {
      id = <project_uid> 
    }
    importArtifacts {
          import_file = <File Name with full path>  
          temporary_directory= < temporary directory used for creating exporting archive >        
    }
    propertyOverride{
          isScheduled = <scheduled_true_false>
          cronScheduling = <cron_string>
          alerting {
            emails= [<email1>,<email2>,...]
            statusList= [<status1>,<status2>,...]
          }
    
     }

}
```


#### Properties explanation

* **import_file** *(mandatory)*
    - The file path to import
    - type: **string**

* **temporary_directory** *(optional)*
    - The directory location to use as the task creates the export archive. 
    - type: **string** 
    - default: USES the host platform temp directory. Ref to JAVA TEMP ...


* **propertyOverride** (optional)
   - Provides an ability to override values thats in export. This provides a flexible option to set environment specific values.  The values thats currently supported are isScheduled,cronScheduling, alerting.




### Examples

#### Importing
```
saagie {
    server {...}

    project {
      id = "e1a67e39-ede6-4845-85b7-9bc683cc928d" 
    }

   
    importArtifacts {
          import_file = "/home/saagie/export/Customer360Pipeline_V1.0.zip"
                    
    }
}
```

### Response Payload Example

It returns back status.

```
{
 "status"="success"
 "job"=[
         {id='f1a67z39-ft98-4845-92b7-9dc683cc928g' name='Customer SF Extract'}
         {id='g8503x43-h43h-9800-2kn4-8drv03p39d03'  name='Customer DB Extract'}

  ]
 "pipeline"=[
         {id='b1fg7639-w398-g845-24b7-f56db1czc928g' name='Customer 360'}
         

  ]



}
}
```



## Implementation Details
### Importing behavior rules :
* the id of the job is not imported.
* if a job with the same name already exists, it's creating a new version of the job.
* if no job exists with the same name, it's creating a new job.

### Processing Logic
* The importJob will scan the zip file first for all Jobs in the zip and then using task projectCreateJob create them in the target environment.  
* Use JobName to determine if a new job to be created or a new version. 
* Once all jobs are created then start processing pipelines. 
* the pipeline.json needs job id's but since the are different the first step is to use the job names to retrieve the jobid and then use this in pipeline.json. 

The output of the export would contain the file with the following format
```
<Root_Folder>
  -Pipeline
    -<UUID of Pipeline>
       pipeline.json - contains the full definition of the pipeline . The json format is exactly the same as that used to create pipeline with an additional name of job instead of just ID's. 

eg:
saagie {
    server {
        url = saagieurl
        login = saagieuserid
        password = saagiepassword
        environment = saagieplatformid
        jwt = true
    }
    project {
        id = saagieprojectid
    }

    pipeline {
          name = "Testing Pipeline with Gradle 1.1.27"
          description = "my description"
          isScheduled = false
        }

    pipelineVersion {
      releaseNote = "Notes"
      jobs = [ {id="b8f1dbee-3f25-40ad-84bd-067ecfc31b14",Name="Job for CS Analytics"},{id="6c474696-b7ec-4365-a941-71b9b955ce45" , Name="Job for CS Analytics"]
    }

  -Job
    -<UUID of Job>
         job.json - Contains the full definition of the job from the export. The json format is exactly the same as that used to create the job. 
         - package
            dump of the archive files eg: For Python Job its python scripts or the zip file that was uploaded.  
```
The importJob job would first check if there are any jobs that needs to be imported. If yes then import the job and on succes, import the pipleline  and if pipelineOverride is provided then only over ride those values and import using the gradle task projectsCreatePipeline. 