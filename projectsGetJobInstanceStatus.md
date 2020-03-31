# Run job

This task allows you to get the status of an existing instance.

The task can be launched with the command ```gradle projectsGetJobInstanceStatus```.

### Configuration

The configuration job allows to get the status of an existing instance.

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to fill the jobs list with ids of the ones to be run.

```
saagie {
    server {...}

    project {
      id = <project_uid> 
    }

    jobinstance {
          id = <jobinstance_uid>
        }
}
```


#### Properties explanation

* **id** *(mandatory)*
    - The unique id of the job instance.  
    - type: **string**

### Examples

#### Starting one job
```
saagie {
    server {...}

    project {
      id = "e1a67e39-ede6-4845-85b7-9bc683cc928d" 
    }

    jobinstance {
          id = "a50cce6b-052d-42bc-bbf0-076df07a9a04"
        }
}
```

### Response Payload Example
```
{"status":"SUCCEEDED"}
```