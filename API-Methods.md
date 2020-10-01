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

