# List Jobs

This task allows you to list all jobs of a project.

The task can be launched with the command ```gradle projectsListJobs```.

### Configuration

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you are ready to go.
```
saagie {
    server {...}
    project {
      id = '...' 
    }
    ...
}
```

#### Properties explanation
* **id** *(mandatory)*
    - The id of the project.  id  can be retrieved using the [ProjectList](https://github.com/saagie/gradle-saagie-dataops-plugin/wiki/projectsList)  gradle task. 
    - type: **string**

### Configuration Examples
```
saagie {
    server {
        url = https://saagie-beta.prod.saagie.io/
        login = 'my-login'
        password = 'my-password'
        environment = 4
    }
    project {
      id = 'e1a67e39-ede6-4845-85b7-9bc683cc928d' 
    }
}
```

### Response Payload Example
```
[
  {
    "id": "b5b88998-a23d-4190-8215-701f382fabfc",
    "name": "Delphix Dump Last day Produciton Data to Sandbox",
    "alias": "delphix_dump",
    "description": "",
    "countJobInstance": 0,
    "versions": [
      {
        "number": 1
      }
    ],
    "category": "Extraction",
    "technology": {
      "id": "d18bdc90-6314-4718-9bcf-cd70df21273b",
      "label": "Bash",
      "isAvailable": true
    },
    "isScheduled": false,
    "cronScheduling": null,
    "scheduleStatus": null,
    "alerting": null,
    "isStreaming": false,
    "creationDate": "2020-03-09T15:48:52.266Z",
    "migrationStatus": null,
    "migrationProjectId": null,
    "isDeletable": true
  },
  {
    "id": "1f57b1ab-deed-4d1f-8f6e-f66e1c332a73",
    "name": "Anaytics",
    "alias": "Anaytics",
    "description": "Analyze data from Data Lake",
    "countJobInstance": 4,
    "versions": [
      {
        "number": 2
      },
      {
        "number": 1
      }
    ],
    "category": "Processing",
    "technology": {
      "id": "13522063-c18b-4ecd-b61f-3bae1e0ad93c",
      "label": "Python",
      "isAvailable": true
    },
    "isScheduled": false,
    "cronScheduling": null,
    "scheduleStatus": null,
    "alerting": {
      "loginEmails": [],
      "emails": [
        "arnaud@saagie.com"
      ],
      "statusList": [
        "FAILED",
        "KILLED"
      ]
    },
    "isStreaming": false,
    "creationDate": "2020-01-30T18:41:04.089Z",
    "migrationStatus": null,
    "migrationProjectId": null,
    "isDeletable": false
  },
  {
    "id": "ee7dd106-2148-498d-8950-75acaa0009a3",
    "name": "Processign CustomerData",
    "alias": "Processing_customer_Data",
    "description": "Analyze customer data",
    "countJobInstance": 10,
    "versions": [
      {
        "number": 2
      },
      {
        "number": 1
      }
    ],
    "category": "Processing",
    "technology": {
      "id": "13522063-c18b-4ecd-b61f-3bae1e0ad93c",
      "label": "Python",
      "isAvailable": true
    },
    "isScheduled": false,
    "cronScheduling": null,
    "scheduleStatus": null,
    "alerting": null,
    "isStreaming": false,
    "creationDate": "2019-08-27T20:31:09.844Z",
    "migrationStatus": null,
    "migrationProjectId": null,
    "isDeletable": false
  }
]
```