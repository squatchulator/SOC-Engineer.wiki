Create Index from Index Template
```
PUT winlogbeat-lc-sysmon-000001
{
  "aliases": {
    "winlogbeat-lc-sysmon": {
      "is_write_index": true
    }
  }
}
```
Move an Index to a new ILM Phase
```
POST _ilm/move/auditbeat-lc-0000XX/
{
  "current_step": { 
    "phase": "hot",
    "action": "complete",
    "name": "complete"
  },
  "next_step": { 
    "phase": "cold",
    "action": "set_priority",
    "name": "set_priority" 
  }
}
```
Check Current Step Matches Current Step Settings Exactly
```
GET /auditbeat-lc-0000XX/_ilm/explain

Make sure that the next action is set_priority or it won’t work
```

Retry ILM for a Specific Index
```
POST auditbeat-lc-000016/_ilm/retry
```
Check if an Index Has Adopted the Right ILM
```
GET /_ilm/policy/leahycenter-lifecycle-policy-1
```


Add index to an exisitng ILM
```
PUT /auditbeat-lc-0000XX/_settings
{
  "index": {
    "lifecycle": {
      "name": "lifecycle-policy"
      "rollover_alias" : "XXbeat-xx"
    }
  }
}
```
Check Watermark Settings Quickly
```
GET /_cluster/settings
```
Check Shards for an Index and What Nodes They Are On
```
GET /_cat/shards/auditbeat-lc-0000XX
```
General Information on Nodes
```
GET /_nodes/
```
Get Information on Specific Index
```
GET /winlogbeat-lc-sysmon-0000XX
```
Get Information on Pipeline
```
GET /_ingest/pipeline
```
Tip: click on any command, then click “open documentation”. It will link you directly to the Elastic documentation page for the command that is being used


