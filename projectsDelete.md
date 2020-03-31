# Delete Project

This task allows you to archive(delete) an existing project.

The task can be launched with the command ```gradle prjectsDelete```.

### Configuration

The configuration allow to delete an existing project.

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to fill the jobs list with ids of the ones to be run.

```
saagie {
    server {...}

    project {
      id = <project_uid> 
    }

}
```


#### Properties explanation

* **id** *(mandatory)*
    - The unique id of the project that will be deleted.
    - type: **string**

### Examples

#### Deleting project
```
saagie {
    server {...}

    project {
      id = "e1a67e39-ede6-4845-85b7-9bc683cc928d" 
    }

}
```

### Response Payload Example

It returns back status.

```
{
 "status": "success"
}
```