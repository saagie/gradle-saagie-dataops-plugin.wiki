# List Projects

This task allows you to list all projects on the environment

The task can be launched with the command ```gradle projectsList```.

### Configuration

#### Configuration object

Once your ```saagie``` object is available on your project with the ```server``` correctly set up,
you are ready to go.
```
saagie {
    server {
        url = <platform_url>
        login = <login>
        password = <password>
        environment = <platform_id>
        proxyHost = <proxy_host>
        proxyPort = <proxy_port>
        acceptSelfSigned = <accept_self_signed>
    }
    ...
}
```

### Configuration Examples
```
saagie {
    server {
        url = https://saagie-beta.prod.saagie.io/
        login = 'my-login'
        password = 'my-password'
        environment = 4
    }
}
```

### Response Payload Example
```
[
  {
    "id": "7ed4289a-230b-4258-b586-d5466fcd4ec5",
    "name": "[Demo] Customer 360",
    "creator": "shivakumar.gokaram",
    "description": "US GTM - Showcase Demo Project",
    "jobsCount": 8,
    "status": "READY"
  },
  {
    "id": "ac10a951-76bb-4493-8435-aba45b8bcf30",
    "name": "[DEMO] Data ingestion & expositions",
    "creator": "adrien.blind",
    "description": "The purpose of this demo is to ingest data from third-part systems, to feed a dataset of the datalake ; consolidated data is then shared accross the IS, through Hive / Impala, as well as through the graphQL API. Sharing is secure, as the dataset is only accessible to granted account, regarding the access policy.",
    "jobsCount": 7,
    "status": "READY"
  }
]
```