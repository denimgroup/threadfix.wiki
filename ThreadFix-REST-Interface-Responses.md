This page is dedicated to displaying the possible responses to the Threadfix REST Interface.

# API Key

### API Auth Error

You should get an authentication error like the following for incorrect or missing API keys.

```json
{
    "message": "Authentication failed, check your API Key.",
    "success": false,
    "responseCode": -1,
    "object": null
}
```

### Restricted API Call Error

Any of the calls that have the ability to write to the Threadfix database can be restricted by editing the API Key accessing those calls to be a 'Restricted API Key'. You should get the following error if you make a restricted API call with a 'Restricted API Key'.

```json
{
    "message": "The requested URL is restricted for your API Key.",
    "success": false,
    "responseCode": -1,
    "object": null
}
```

# Teams

### Create Team Success

```json
{
    "message": "",
    "success": true,
    "responseCode": -1,
    "object": {
        "id": 1,
        "infoVulnCount": 0,
        "lowVulnCount": 0,
        "mediumVulnCount": 0,
        "highVulnCount": 0,
        "criticalVulnCount": 0,
        "totalVulnCount": 0,
        "name": "TEST123",
        "applications": null
    }
}
```

### Create Team Possible Failures

#### Name Param Missing

```json
{
    "message": "\"name\" parameter was not present, new Team creation failed.",
    "success": false,
    "responseCode": -1,
    "object": null
}
```

### Get Team Success

```json
{
    "message": "",
    "success": true,
    "responseCode": -1,
    "object": {
        "id": 2,
        "infoVulnCount": 0,
        "lowVulnCount": 0,
        "mediumVulnCount": 0,
        "highVulnCount": 0,
        "criticalVulnCount": 0,
        "totalVulnCount": 0,
        "name": "TEST 123",
        "applications": []
    }
}
```

### Get Team Possible Failures

#### Invalid Team ID

```json
{
    "message": "Team Lookup failed.",
    "success": false,
    "responseCode": -1,
    "object": null
}
```

#### Invalid Team Name

```json
{
    "message": "No team found with name 'TET123'",
    "success": false,
    "responseCode": -1,
    "object": null
}
```

### Get All Teams Success

```json
{
    "message": "",
    "success": true,
    "responseCode": -1,
    "object": [
        {
            "id": 11,
            "infoVulnCount": 0,
            "lowVulnCount": 0,
            "mediumVulnCount": 0,
            "highVulnCount": 0,
            "criticalVulnCount": 0,
            "totalVulnCount": 0,
            "name": "Team 1",
            "applications": [

            ]
        },
        {
            "id": 4,
            "infoVulnCount": 16,
            "lowVulnCount": 60,
            "mediumVulnCount": 2,
            "highVulnCount": 6,
            "criticalVulnCount": 0,
            "totalVulnCount": 84,
            "name": "Team 2",
            "applications": [
                {
                    "id": 4,
                    "name": "Test 1"
                }
            ]
        }
    ]
}
```

# Applications

### Create Application Success

```json
{
    "message": "",
    "success": true,
    "responseCode": -1,
    "object": {
        "id": 1,
        "name": "Test App 1",
        "url": "http://example.com",
        "uniqueId": null,
        "applicationCriticality": {
            "id": 1,
            "name": "Low"
        },
        "grcApplication": null,
        "scans": null,
        "infoVulnCount": 0,
        "lowVulnCount": 0,
        "mediumVulnCount": 0,
        "highVulnCount": 0,
        "criticalVulnCount": 0,
        "totalVulnCount": 0,
        "waf": null,
        "organization": {
            "id": 1,
            "name": "TEST 123"
        }
    }
}
```

### Create Application Possible Failures

#### Application Name Param Missing

```json
{
    "message": "New Team creation failed.",
    "success": false,
    "responseCode": -1,
    "object": null
}
```

### Get Application Success

```json
{
    "message": "",
    "success": true,
    "responseCode": -1,
    "object": {
        "id": 1,
        "name": "Test App 1",
        "url": "http://example.com",
        "uniqueId": null,
        "applicationCriticality": {
            "id": 1,
            "name": "Low"
        },
        "grcApplication": null,
        "scans": null,
        "infoVulnCount": 0,
        "lowVulnCount": 0,
        "mediumVulnCount": 0,
        "highVulnCount": 0,
        "criticalVulnCount": 0,
        "totalVulnCount": 0,
        "waf": null,
        "organization": {
            "id": 1,
            "name": "TEST 123"
        }
    }
}
```

### Get Application Possible Failures

#### Invalid Application ID / Name

```json
{
    "message": "Application lookup failed. Check your ID.",
    "success": false,
    "responseCode": -1,
    "object": null
}
```

### Set Application Parameters Success

```json
{
    "message": "",
    "success": true,
    "responseCode": -1,
    "object": {
        "id": 1,
        "name": "Test App 1",
        "url": "http://example.com",
        "uniqueId": null,
        "applicationCriticality": {
            "id": 1,
            "name": "Low"
        },
        "grcApplication": null,
        "scans": null,
        "infoVulnCount": 0,
        "lowVulnCount": 0,
        "mediumVulnCount": 0,
        "highVulnCount": 0,
        "criticalVulnCount": 0,
        "totalVulnCount": 0,
        "waf": null,
        "organization": {
            "id": 1,
            "name": "TEST 123"
        }
    }
}
```

### Set Application WAF Success

```json
{
    "message": "",
    "success": true,
    "responseCode": -1,
    "object": {
        "id": 4,
        "name": "Test Name 1",
        "url": null,
        "uniqueId": null,
        "applicationCriticality": {
            "id": 1,
            "name": "Low"
        },
        "grcApplication": null,
        "scans": [],
        "infoVulnCount": 0,
        "lowVulnCount": 0,
        "mediumVulnCount": 0,
        "highVulnCount": 0,
        "criticalVulnCount": 0,
        "totalVulnCount": 0,
        "waf": {
            "id": 1,
            "name": "DG mod_security"
        },
        "organization": {
            "id": 2,
            "name": "TEST 123"
        }
    }
}
```

### Set Application WAF Possible Failures

#### Invalid WAF ID

```json
{
    "message": "WAF lookup failed. Check your ID.",
    "success": false,
    "responseCode": -1,
    "object": null
}
```

#### Invalid Application ID (WAF)

```json
{
    "message": "Application lookup failed. Check your ID.",
    "success": false,
    "responseCode": -1,
    "object": null
}
```