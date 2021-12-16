# Export Artifacts ( Job, Pipeline , Apps etc)

This task allows you to export artifacts like jobs, pipelines, apps and environment variables  so it can be imported to a new project or environment.

> **IMPORTANT**
>
> It allows also export "Graph" Pipelines if your product's version of Saagie has been upgraded with this major feature.
>
> In this case and if you want export pipelines, don't forget set `has_graph_pipelines` to true in project fields.

The task can be launched with the command ```gradle projectsExport```.

## Configuration

The configuration job allows to run job.

### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to fill the jobs list with ids of the ones to be run.

```
saagie {
    newTaskContext {}
    server {...}

    project {
      id = <project_uid> 
      include_all_artifacts=<true|false>
      has_graph_pipelines=<true|false>
    }

    job {
          ids = ['job_id1','job_id2'....] 
        }
    pipeline {
          ids = ['pipeline_id1','pipeline_id2'.....]
          include_job=<true|false>
    }
    
    env {
         scope = <global|project>
         include_all_var=<true|false>
         name = ['env_id1','env_id2']
     }

     dockerRegistry {
         include_all=<true|false>
         name = [ 'RegistryURL';'Username' , 'RegistryURL';'Username' ]
     }
     
     apps {
         ids = ['app_id1','app_id2'.....]
         include_all_versions = <true|false>
         include_dockercredentials = <true|false>
     }

    exportArtifacts {
          export_file = <File name and path to store the exported artifact archive>
          overwrite= <if a previous file exists overwrite true | false> 
          temporary_directory= < temporary directory used for creating exporting archive >
    }
}
```

### Properties explanation

## newTaskContext
* Usefull when declaring multiple customs tasks in the same build, with this property you are sure that each task is in different configuration context. 

## Project
* **id** 
    - The project ID to export artifacts from. 
    - type: **string**
* **include_all_artifacts** *(optional)*
    - If set to true, the export will include all the artifacts from the project including environment variables, pipelines and jobs. 
    - type: **boolean**
    - default: false

* **has_graph_pipelines** *(optional)*
  - If your product's version of Saagie has been upgraded with `Graph Pipelines` major feature, set to true.
  - type: **boolean**
  - default: false

## Job
* **ids** 
    - The unique list to comma separated job ids  that will be exported
    - type: **string**

## Pipeline
* **ids** 
    - The unique list of pipeline ids that will be exported.
    - type: **string**

* **include_job** *(optional)*
    - If set to true, the export will include all the jobs defined in the pipeline. 
    - type: **boolean**
    - default: false

* **include_all_versions** *(optional)*
  - If set to true, the export will include all the versions defined in the pipeline.
  - type: **boolean**
  - default: false

## Environment Variables
* **scope** 
    - Specify the type of Environment Variable ( Global or Project Specific )
    - type: **string**
    - default: project

* **name** *(optional)*
    - The unique list of environment variable names that will be exported.
    - type: **string**

* **include_all_var** *(optional)*
    - If set to true, the export will include all the environment variables. name is not required if this is set to true.  
    - type: **boolean**
    - default: false

## Docker Credentials (Not Supported in Current Release)
* **name** *(optional)*
    - The unique list of Docker Registry name that will be exported. The format is <URL;Username>
    - type: **string**

* **include_all** *(optional)*
    - If set to true, the export will include all the docker registry entires. name is not required if this is set to true.  
    - type: **boolean**
    - default: false

## Apps (Not Supported in Current Release)
* **ids** 
    - The unique list to comma separated app ids  that will be exported
    - type: **string**

* **include_all_versions** *(optional)*
    - If set to true, the export will include all the versions of the of the app. 
    - type: **boolean**
    - default: false


* **include_dockercredentials** *(optional)*
    - If set to true, the export will include all the docker credentials used by the APP. 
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

    project {
      id = "e1a67e39-ede6-4845-85b7-9bc683cc928d" 
    }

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

### Export folder examples

* For instance to export jobs, this task would generate a zip file that has the following structure:

  ```
  <Root_Folder>
    -Job
      -<UUID of Job>
           job.json - Contains the full definition of the job from the export. The json format is exactly the same as that used to create the job. 
           - package
              dump of the archive files eg: For Python Job its python scripts or the zip file that was uploaded. 
  ```


* For instance to export pipelines, the zip file generated by the export should be in the following format:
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

# UseCases
##  Move / Copy a project to a new platform
Export at the project level by specifying the Project ID and setting the include_all_artifacts to true. 

##  Move / Copy a Selective list of Pipelines and its dependent Jobs
Export pipelines by providing a list and then set include_job to true to include jobs. 