# Update a project

This task allows you to update an existing project

The task can be launched with the command ```gradle projectsUpdate```.

### Configuration

The configuration allows to create a new project.

#### Configuration object

Once your ```saagie``` object is available on your platform with the ```server``` correctly set up,
you need to fill the project details. 
```
saagie {
    server {...}

    project {
          id= <project id>
          name = <project_name>
          description = <project_description>
          technologyByCategory = [ {
            category= <Category for Processing>
            technologyid = [<technology_id>,<technology_id>,<technology_id>]
          },
          {
            category= <Category for Processing>
            technologyid = [<technology_id>,<technology_id>,<technology_id>]
          }
          ]
        },
        authorizedgroups = [ { id='group id ', role = 'type of Authroization role'} ]
}
```

#### Properties explanation
* **id** *(mandatory)*
    - The id of the project that will be updated.
    - type: **string**

* **name** *(mandatory)*
    - The name of the job that will be created.
    - type: **string**

* **description** *(optional)*
    - The description of the project that will be created.
    - type: **string**

* **technologybycategory** *(mandatory)*
      List of 
    - **category**: 
          - The category for the processing.
          - type : **string**
          - default: Processing
          - accepted values: "Extraction, "Processing", "Smart App"

    - **technologyid** List of technologies. This can be retrieved using gradle task [technologyList](https://github.com/saagie/gradle-saagie-dataops-plugin/wiki/technologyList).  

* **authorizedgroups** *(mandatory)*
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
          id = '500c0ac9-3d87-413d-b563-d2c06c0d9524',
          name = "My Project",
          description = "my description",
          category = "Processing",
          technologybycategory = {
              [ { category = 'Extraction', technologyid=['e1a67e39-ede6-4845-85b7-9bc683cc928d',"7ed4289a-230b-4258-b586-d5466fcd4ec5"]}]
        },
          authorizedgroups = { [ { id = 'ac10a951-76bb-4493-8435-aba45b8bcf30', role='ROLE_PROJECT_VIEWER'} ] }        
}
```

### Response Payload Example
```
{
 "project": {
    "id" : "500c0ac9-3d87-413d-b563-d2c06c0d9524"
  }
}
```