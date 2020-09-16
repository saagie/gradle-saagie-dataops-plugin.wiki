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