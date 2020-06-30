# Export Artifacts ( Job, Pipeline and Apps etc)

This task allows you to export artifacts from V1 ( Manager ) like jobs, pipelines, apps etc  into V2 format so it can be imported into V2. 

The task can be launched with the command ```gradle projectsExportV1```.

### Configuration

The configuration job allows to run job.

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to fill the jobs list with ids of the ones to be run.

```
saagie {
    server {...}

    job {
          ids = ['job_id1','job_id2'....] 
          include_all_versions=<true|false>
        }
    pipeline {
          ids = ['pipeline_id1','pipeline_id2'.....]
          include_job=<true|false>
          include_all_versions=<true|false>
    }
    env {
         include_all_var=<true|false>
         name = ['env_id1','env_id2']
     }
    exportArtifacts {
          export_file = <File name and path to store the exported artifact archive>
          overwrite= <if a previous file exists overwrite true | false> 
          temporary_directory= < temporary directory used for creating exporting archive >
    }
}
```


#### Properties explanation
* Either Job or Pipeline ID's are mandatory. 

## Job
* **ids** 
    - The unique list to comma separated job ids  that will be exported
    - type: **string**

* **include_all_versions** *(optional)*
    - If set to true, the export will include all the versions for jobs . 
    - type: **boolean**
    - default: false

## Pipeline
* **ids** 
    - The unique list of pipeline ids that will be exported.
    - type: **string**

* **include_job** *(optional)*
    - If set to true, the export will include all the jobs defined in the pipeline. 
    - type: **boolean**
    - default: false

* **include_all_versions** *(optional)*
    - If set to true, the export will include all the versions of the pipeline . 
    - type: **boolean**
    - default: false

## Environment Variables

* **name** *(optional)*
    - The unique list of environment variable names that will be exported.
    - type: **string**

* **include_all_var** *(optional)*
    - If set to true, the export will include all the environment variables. name is not required if this is set to true.  
    - type: **boolean**
    - default: false

## export
* **export_file** *(mandatory)*
    - The file name with full path for the export archive. The exported file is of zip format and needs to end with .zip extension. 
    - type: **string**

* **overwrite** *(optional)*
    - if a previous version of file exists, overwrite the file. 
    - type: **boolean** ( true | false)
    - default: false 

* **temporary_directory** *(optional)*
    - The directory location to use as the task creates the export archive. 
    - type: **string** 
    - default: USES the host platform temp directory. Ref to JAVA TEMP ...

### Examples

#### Starting one job
```
saagie {
    server {...}

    job {
          id = "500c0ac9-3d87-413d-b563-d2c06c0d9524"
        }
    exportArtifacts {
          export_file = "./job/export.zip"
          overwrite=true
	  temporary_directory='/tmp'
    }
}
```

### Response Payload Example

It returns back status.

```
{
 "status": "success"
 "exportfile": "/home/saagie/export/MyAnalyticsJob_V1.0.zip"
}
```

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





