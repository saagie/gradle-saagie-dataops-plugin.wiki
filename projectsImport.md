# Import Artifacts ( Job, Pipeline Apps etc)

This task allows to import artifacts like Jobs, Pipelines, Apps, etc, generated from Export Artifacts. 

> **IMPORTANT**
>
> It allows also import "Graph" Pipelines if your product's version of Saagie has been upgraded with this major feature.
>
> As mention in [Export Artifact](projectsExport) section, if your project embeds “Graph” pipelines, make sure to set the flag `has_graph_pipelines` to true.

The task can be launched with the command ```gradle projectsImport```.

### Configuration

The configuration job allows to import jobs, pipelines & apps.

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to fill the jobs list with ids of the ones to be run.

```
saagie {
    server {...}

    project {
      id = <project_uid> 
      has_graph_pipelines = <if your product's version use graph pipelines>
    }
    importArtifacts {
          import_file = <File Name with full path>  
          temporary_directory= < temporary directory used for extracting archive >        
    }
    propertyOverride{
          isScheduled = <scheduled_true_false>
          cronScheduling = <cron_string>
          alerting {
            emails= [<email1>,<email2>,...]
            statusList= [<status1>,<status2>,...]
          }
          scope = <project | global>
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
   - Provides an ability to override values thats in export. This provides a flexible option to set environment specific values.  The values thats currently supported are isScheduled, cronScheduling, alerting and Variable scope. 


* **has_graph_pipelines** (optional)
  - Indicates whether your project can contain pipelines as a graph. (Recommended if your platform has this feature)
  - type: **boolean**
  - default: false

 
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
         { id='f1a67z39-ft98-4845-92b7-9dc683cc928g' name='Customer SF Extract' }
         { id='g8503x43-h43h-9800-2kn4-8drv03p39d03'  name='Customer DB Extract' }
 ]
 "pipeline"=[
         { id='b1fg7639-w398-g845-24b7-f56db1czc928g' name='Customer 360' }
 ]
}
```

### Implementation Details

* For instance to import job, the folder from the export used by the import should be in the following format:
  ```
  <Root_Folder>
    -Job
      -<UUID of Job>
           job.json - Contains the full definition of the job from the export. The json format is exactly the same as that used to create the job. 
           - package
              dump of the archive files eg: For Python Job its python scripts or the zip file that was uploaded. 
  ```
  The import job would read the job.json and if jobOverride is provided then only over ride those values and import using the gradle task `projectsCreateJob`.


* For instance to import pipeline, the folder from the export used by the import should be in the following format:
  ```
  <Root_Folder>
    -Pipeline
      -<UUID of Pipeline>
         pipeline.json - contains the full definition of the pipeline . The json format is exactly the same as that used to create pipeline
  
  (If include_job is set then it will also inlcude the export of the associated jobs that are part of the pipeline.)
    -Job
      -<UUID of Job>
           job.json - Contains the full definition of the job from the export. The json format is exactly the same as that used to create the job. 
           - package
              dump of the archive files eg: For Python Job its python scripts or the zip file that was uploaded.  
  ```
  The import job would first check if there are any jobs that needs to be imported. If yes then it imports the job and on success, it imports the pipleline  and if pipelineOverride is provided then only over ride those values and import using the gradle task `projectsCreatePipeline` or `projectsCreateGraphPipeline` if `has_graph_pipelines` is set to true.