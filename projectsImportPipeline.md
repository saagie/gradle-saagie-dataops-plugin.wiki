# Import pipeline

This task allows to import pipeline using the artifacts generated from Export pipeline. 

The task can be launched with the command ```gradle projectsImportPipeline```.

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
    import {
          import_file = <File Name with full path>          
    }
    pipelineOverride{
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

* **pipelineOverride** (optional)
   - Provides an ability to override values thats in export. This provides a flexible option to set environment specific values.  The values thats currently supported are isScheduled,cronScheduling, alerting.




### Examples

#### Starting one job
```
saagie {
    server {...}

    project {
      id = "e1a67e39-ede6-4845-85b7-9bc683cc928d" 
    }

   
    import {
          import_file = "/home/saagie/export/Customer360Pipeline_V1.0.zip"
                    
    }
}
```

### Response Payload Example

It returns back status.

```
{
 "status": "success"
 "id": "f1a67z39-ft98-4845-92b7-9dc683cc928g"
}
```



### Implementation Details

The output of the export would contain the file with the following format
```
<Root_Folder>
  -Pipeline
    -<UUID of Pipeline>
       pipeline.json - contains the full definition of the pipeline . The json format is exactly the same as that used to create pipeline

(If include_job is set then it will also inlcude the export of the associated jobs that are part of the pipeline. )
  -Job
    -<UUID of Job>
         job.json - Contains the full definition of the job from the export. The json format is exactly the same as that used to create the job. 
         - package
            dump of the archive files eg: For Python Job its python scripts or the zip file that was uploaded.  
```
The import job would first check if there are any jobs that needs to be imported. If yes then import the job and on succes, import the pipleline  and if pipelineOverride is provided then only over ride those values and import using the gradle task projectsCreatePipeline. 