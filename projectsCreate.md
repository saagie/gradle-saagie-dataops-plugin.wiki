# Create project

This task allows you to create a new project

The task can be launched with the command ```gradle projectsCreate```.

### Configuration

The configuration allows to create a new project.

#### Configuration object

Once your ```saagie``` object is available on your platform with the ```server``` correctly set up,
you need to fill the project details. 
```
saagie {
    server {...}

    project {
          name = <project_name>
          description = <project_description>
          technologyByCategory = [
              {
                category = <Category for Processing>
                technologyid = [<technology_id>,<technology_id>,<technology_id>]
              }
              {
                category = <Category for Processing>
                technologyid = [<technology_id>,<technology_id>,<technology_id>]
              }
          ]
        authorizedGroups = [
            {
               id = 'group id'
               role = 'type of Authorization role'
            }
        ]
}
```

#### Properties explanation

* **name** *(mandatory)*
    - The name of the job that will be created.
    - type: **string**

* **description** *(optional)*
    - The description of the project that will be created.
    - type: **string**

* **technologyByCategory** *(mandatory)*
      List of 
    - **category**: 
          - The category for the processing.
          - type : **string**
          - default: Processing
          - accepted values: "Extraction, "Processing", "Smart App"

    - **technologyid** List of technologies. This can be retrieved using gradle task [technologyList](https://github.com/saagie/gradle-saagie-dataops-plugin/wiki/technologyList).  

* **authorizedGroups** *(mandatory)*
       List of 
    - **id**: 
          - ID of the group to grant access to this project. Group ID can be retrieved using gradle task [groupList](https://github.com/saagie/gradle-saagie-dataops-plugin/wiki/groupList)
          - type : **string**
    - **role**: 
          - The access level type.
          - type : **string**
          - default: ROLE_PROJECT_VIEWER
          - accepted values: "ROLE_PROJECT_VIEWER, "ROLE_PROJECT_EDITOR", "ROLE_PROJECT_MANAGER"
         

### Examples

####
```saagie {
    server {...}

    project {  
          name = "My Project"
          description = "my description"
          technologyByCategory = [
            {
                category = 'Extraction'
                technologyid = ['e1a67e39-ede6-4845-85b7-9bc683cc928d',"7ed4289a-230b-4258-b586-d5466fcd4ec5"]
            }
          ]
          authorizedGroups = [
            { 
                id = 'groupe-test'
                role ='ROLE_PROJECT_VIEWER'
            } 
          ]
    }
}
```

### Response Payload Example
```
{
 "project": {
    "id" : "500c0ac9-3d87-413d-b563-d2c06c0d9524",
    "name" : "My Project",
    "description" : "my description"
  }
}
```
