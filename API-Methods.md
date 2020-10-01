Some of the processes within the application work in an API-like way. We will give examples of each method in this section.


# Recon

This will start the recon process on given domains. This includes asset discovery, ip resolution and probing.
All the domains will be added to our `domains` MongoDB collection. This collection will be used for asset monitoring.

## POST /start_recon/

Here is an example json request

`{"domain":["example.com","example2.com","example3.com"]}`

### Response
`{"INFO": "Recon started against ["example.com","example2.com","example3.com"]"}`

# Custom vulnerabilities
Only code vulnerabilities are supported at the moment.  
This request will add a `code_vulnerability` to our `code_vulnerabilities` collection within MongoDB.  

## POST /add_code_vulnerability/

```
{  
  "Title": "Unrestricted Spring's RequestMapping makes the method vulnerable to CSRF attacks",  
  "Description": "Tool title \n tool description",  
  "Component": "src/main/java/org/owasp/webwolf/FileServer.java",  
  "Line": 25,  
  "Affected_code": "string",  
  "Commit": "261283c",  
 "Username": "username",  
  "Pipeline_name": "name",  
  "Language": "spa/eng",  
  "Hash": "hash",  
  "Severity_tool": "Severity"  
}  
```

This will add a document with a similar structure to our mongo database and send the following information to our dashboards.  
This will be sent to the `code_vuln` index

```
vuln_to_add = {
    'vulnerability_id': 'mongoID for querying',
    'vulnerability_title': 'Title',
    'vulnerability_description': 'Description',
    'vulnerability_component': 'Component',
    'vulnerability_line': 'Line',
    'vulnerability_affected_code': 'Affected code',
    'vulnerability_first_commit': 'First commit',
    'vulnerability_last_commit': 'Last commit',
    'vulnerability_username': 'Username',
    'vulnerability_pipeline_name': 'Pipeline name',
    'vulnerability_language': 'spa/eng',
    'vulnerability_hash': 'hash',
    'vulnerability_severity_tool': 'Severity from the tool',
    'vulnerability_severity': 'Severity from our local database',
    'vulnerability_observation': {
        'vulnerability_observation_title': 'Observation description',
        'vulnerability_observation_note': 'Observation note',
        'vulnerability_implication': 'Implication',
        'vulnerability_recommendation_title': 'Recommendation',
        'vulnerability_recommendation_note': 'Recommendation note',
        'vulnerability_severity': 'Severity'
    },
    'vulnerability_first_seen': 'Date found',
    'vulnerability_last_seen': 'Last seen',
    'vulnerability_vuln_type': 'code',
    'vulnerability_state': 'new'
}
```

# Synchronization
The application updates itself but, if we need the sync to happen on demand, we need to "force it".

## POST /update_elasticsearch/
`{}`

This will sync our local mongo database with our elasticsearch instance. Mainly used for dashboards.  
The following collections will be synchronized:
- resources
- web_vulnerabilities
- infra_vulnerabilities
- code_vulnerabilities

## POST /update_elasticsearch_logs/
`{}`  

This will sync our 'logs' collection. This collection contains information on whats going on inside the application. Things such as resources found, vulnerabilities found and some other notifications.  
Only the collection `logs` will synchronize.

## POST /sync_redmine/
`{}`

This call is going to check the state of our local database in comparisson to our redmine instance.  
This does not mean that the ONLY way to update Redmine is with this method because each vulnerability is uploaded when found so the case in which a vulnerability is present locally but not on our ticketing app should never occur.

The use cases are the following
- We have added a redmine issue by hand and we want it to appear in our local database and elasticsearch instance
- We have modified an existing redmine issue (ex: Severity change) and we want the local database and dashboards to be updated
