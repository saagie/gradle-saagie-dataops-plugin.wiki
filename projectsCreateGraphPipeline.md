# Create Pipeline

>**NOTE**
>
>This task is only available if your product's version of Saagie has been upgraded with `Graph Pipelines` major feature.
>
>If it's not the case, use the task `projectsCreatePipeline` instead.

This task allows you to create a new pipeline in the project, using a [DAG](https://en.wikipedia.org/wiki/Directed_acyclic_graph) type graphics format.

The task can be launched with the command ```gradle projectsCreateGraphPipeline```.


### Configuration

The configuration object pipeline allows to create a graph pipeline in the project.

A graph pipeline is a pipeline whose format is a [directed acyclic graph (DAG)](https://en.wikipedia.org/wiki/Directed_acyclic_graph) allowing you more possibilities than a classic linear pipeline.
Indeed with graph type pipelines, you can parallelize jobs or condition them.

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
      name = <pipeline_name>
      description = <pipeline_description>
      executionVariables = <pipeline_executionVariables>
      hasExecutionVariablesEnabled = <pipeline_hasExecutionVariablesEnabled>
      isScheduled = <scheduled_true_false>
      cronScheduling = <cron_string>
      alerting {
        emails = [<email1>,<email2>,...]
        statusList = [<status1>,<status2>,...]
      }
    }
     
    pipelineVersion {
      releaseNote = <release_note>
      graph {
          jobNodes = [
              {
                  id = <unique uuid representing your job node in the graph>
                  position {
                      x = <position in x-axis of this job node>
                      y = <position in y-axis of this job node>
                  }
                  nextNodes = <List of next node IDs of this job node>
                  job {
                      id = <job_id>
                  }
              }
          ]
          conditionNodes = [
              {
                  id = <unique uuid representing your condition node in the graph>
                  position {
                      x = <position in x-axis of this condition node>
                      y = <position in y-axis of this condition node>
                  }
                  nextNodesSuccess = <List of next job node IDs of this condition node if this condition is successful>
                  nextNodesFailure = <List of next job node IDs of this condition node if this condition fails> 
              }
          ]
      }
    }
}
```

#### Properties explanation

* **name** *(mandatory)*
    - The name of the pipeline that will be created.
    - type: **string**
    
* **description**
    - Pipeline's description.
    - type: **string**

* **executionVariables**
    - The execution variables of the pipeline that will be created. The variable format allowed is "key=value", each separated by a carriage return, allowed characters for key name are: alphanumeric and underscore.
    - type: **string**
    - default: null    

* **hasExecutionVariablesEnabled**
    - enable/disable using of execution variables in a pipeline
    - type: **boolean**
    - default: false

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
    

* **graph** *(mandatory)*
  - Directed acyclic graph of nodes that constitute the pipeline. These nodes can be of type job (`jobNode`) or of condition type (`conditionNode`).
  - type: **custom structure**
  - mandatory fields: **jobNodes** ; **conditionNodes**
  

* **jobNodes**
  - Array of nodes of type job (`jobNode`). These nodes represent the jobs of the pipeline.
  - type: **array of custom structure**
  - fields: 
    - **id**: Unique uuid representing job node in the graph.
    - **position**: Node's position in UI.
    - **job**: Structure allows to define the job of this node.
    - **nextNodes**: List of next nodes IDs of this job node. Next nodes can be type job node or condition node.

* **job**
  - Job linked to a node.
  - type: **custom structure**
  - field:
    - **id**: job ID's


* **conditionNodes**
  - Array of nodes of type condition (`conditionNode`). These nodes represent the conditions of the pipeline.
  - type: **array of custom structure**
  - fields:
    - **id**: Unique uuid representing your condition node in the graph
    - **position**: Node's position in UI
    - **nextNodesSuccess**: List of next job nodes IDs of this condition node if this condition is successful. Next nodes can be only type job node.
    - **nextNodesFailure**: List of next job nodes IDs of this condition node if this condition fails. Next nodes can be only type job node.

#### Response Payload
```
{
  "id" : <id of the created pipeline>
}
```

### Example

```saagie {
    server {...}

    project {
      id = "e1a67e39-ede6-4845-85b7-9bc683cc928d" 
    }

    pipeline {
          name = "My DAG Pipeline"
          description = "my description
          executionVariables = "total_months=12"
          hasExecutionVariablesEnabled = true
          isScheduled = false
        }
     
    pipelineVersion {
      releaseNote = "my release note"
      graph {
          jobNodes = [
              {
                  id = "72187690-d7f4-11eb-b632-f10974faf871"
                  position {
                      x = 650
                      y = 90
                  }
                  nextNodes = ["12187690-d7f4-11eb-b632-f10974faf871"]
                  job {
                      id = "4ee4ea88-ecde-413c-b200-00ab8f77e658"
                  }
              },
              {
                  id = "81f96790-d7f4-11eb-b632-f10974faf871"
                  position {
                      x = 670
                      y = 190
                  }
                  nextNodes = []
                  job {
                      id = "4ee4ea88-ecde-413c-b200-00ab8f77e658"
                  }
              },
              {
                  id = "71f96790-d7f4-11eb-b632-f10974faf871"
                  nextNodes = ["81f96790-d7f4-11eb-b632-f10974faf871"]
                  job {
                      id = "4ee4ea88-ecde-413c-b200-00ab8f77e658"
                  }
              }
          ]
          conditionNodes = [
              {
                  id = "12187690-d7f4-11eb-b632-f10974faf871"
                  nextNodesSuccess = ["71f96790-d7f4-11eb-b632-f10974faf871"]
                  nextNodesFailure = ["81f96790-d7f4-11eb-b632-f10974faf871"]
              }
          ]
      }
    }
}
```

### Response Payload Example
```
{
  "id" : "450c0ac9-3d87-413d-b563-d2c06c0d9524"
}
```
