# Run job

This task allows you to run an existing job.

The task can be launched with the command ```gradle projectsRunJob```.

### Configuration

The configuration allows to run a job.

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
    - The unique id of the job that will be executed.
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

### Response Payload Example

It returns the id of the job instance and status 

```
{
 "runJob": {
    "id" : "a50cce6b-052d-42bc-bbf0-076df07a9a04",
    "status":"REQUESTED"
   }
}
```