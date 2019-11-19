# Export job

This task allows you to export an existing job so it can be imported to a new project or environment. 

The task can be launched with the command ```gradle projectsExportJob```.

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
}
```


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