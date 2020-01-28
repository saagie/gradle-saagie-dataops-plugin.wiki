# Export Artifacts ( Job, Pipeline , Apps etc)

This task allows you to export artifacts like jobs, pipeline, apps etc  so it can be imported to a new project or environment. 

The task can be launched with the command ```gradle projectsExport```.

### Configuration

The configuration job allows to run job.

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to fill the jobs list with ids of the ones to be run.

```
saagie {
    server {...}

    project {
      id = <project_uid> 
    }

    job {
          id = <job_uid>
        }
    pipeline {
          id = <pipeline_uid>
          include_job=<true|false>
    }
    export {
          export_file_path = <path to store the exported artifact>
          overwrite= <if a previous file exists overwrite true | false>          
    }
}
```


#### Properties explanation
* Either Job or Pipeline ID's are mandatory. 

## Job
* **id** 
    - The unique id of the job that will be exported.
    - type: **string**

## Pipeline
* **id** 
    - The unique id of the pipeline that will be exported.
    - type: **string**

* **include_job** *(optional)*
    - If set to true, the export will include all the jobs defined in the pipeline. 
    - type: **boolean**
    - default: false

## export
* **export_file_path** *(mandatory)*
    - The file path to store the exported artifact
    - type: **string**

* **overwrite** *(optional)*
    - if a previous version of file exists, overwrite the file. 
    - type: **boolean** ( true | false)
    - default: false 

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
    export {
          export_file_path = "/home/saagie/export/"
          overwrite=true          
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

### Importing behavior rules :
the id of the job is not imported.
if a job with the same name already exists, it's creating a new version of the job.
if no job exists with the same name, it's creating a new job.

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