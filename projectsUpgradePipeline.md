# Upgrade linear Pipeline

>**NOTE**
>
>If your product's version of Saagie has been upgraded with `Graph Pipelines` major feature, we recommend that you use `projectsUpgradeGraphPipeline` instead of this task which is now deprecated.
>Indeed you can still add new version linear with this new method, even if some form of graph is used.
>
>Otherwise, if you're still on not updated version, you can always use this task like before.

This task allows you to upgrade an existing linear pipeline in the project to a new version. 

The task can be launched with the command ```gradle projectsUpdatePipeline```.


### Configuration

The configuration object pipeline allows to upgrade a linear pipeline in the project.

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you need to fill the pipeline which will be created.
```
saagie {
    server {...}

    project {
      id = <project_uid> 
    }

    pipeline {
          id = <pipeline_uid>
          name = <pipeline_name>
          description = <pipeline_description>
          isScheduled = <scheduled_true_false>
          cronScheduling = <cron_string>
          alerting {
            emails= [<email1>,<email2>,...]
            statusList= [<status1>,<status2>,...]
          }
        }
     
    pipelineVersion {
      releaseNote = <release_note>
      jobs = <List of Job ID 's in sequence to be executed in the pipeline>
    }
}
```

#### Properties explanation

* **id** *(mandatory)*
    - The unique id of the pipeline that will be updated.
    - type: **string**

* **name** 
    - The name of the pipeline that will be created.
    - type: **string**


* **description**
    - Pipeline's description.
    - type: **string**

* **isScheduled**
    - enable/disable scheduling on a pipeline
    - type: **boolean**
    - default: false

* **cronScheduling** *(mandatory if isScheduled is true)*
    - cron string for scheduling
    - type: **string**

* **alerting / emails** 
    - array of emails to be notified
    - type: **array of string**
    - accepted values: REQUESTED, QUEUED, RUNNING, FAILED, KILLED, KILLING, SUCCEEDED

* **alerting / statusList** 
    - Array of status to be notified
    - type: **array of string**
    - accepted values: REQUESTED, QUEUED, RUNNING, FAILED, KILLED, KILLING, SUCCEEDED 

* **releaseNote**
    - Pipeline's release note.
    - type: **string**

* **jobs**
    - List of job ID's that constitute the pipeline. The execution order is sequential in the order of sequence of jobs ID's provided in the list. 
    - type: **array of string**



### Examples

#### Python
```saagie {
    server {...}

    project {
      id = "e1a67e39-ede6-4845-85b7-9bc683cc928d" 
    }

    pipeline {
          name = "My Pipeline"
          description = "my description
          isScheduled = false
        }
     
    pipelineVersion {
      releaseNote = <release_note>
      jobs = [ "z1r63e49-ede6-4845-85b7-9bc683cc928d", "34fdr4t4-ede6-4845-85b7-tr34df67bgqw" ]
    }
}
```

### Response Payload Example
```
{
 "status": "success"
}
```
