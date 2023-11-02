# Elastic Stack Maintinence Protocol
> By following this procedure, you can ensure that everything in your stack is working correctly and that you are able to ingest, index, and analyze all necessary data.
## Step 1: Check Elastic Nodes
- Verify that all Elasticsearch nodes are running and healthy.
  - From Kibana homepage: `Stack Monitoring -> Elasticsearch (Overview) -> Nodes`
  - OR, in `Dev Tools`, run `GET /_nodes/`
- Check the Elasticsearch logs for any errors or warnings that could indicate a problem.
  - On target node: `journalctl -xe` or `cat /var/log/elasticsearch/elasticsearch.log`
- Monitor the Elasticsearch cluster health using the Elasticsearch API or Kibana's Cluster Health page.
  - Using `Dev Tools`, run `GET /_cluster/health/`
## Step 2: Check Logstash Ingest
- Verify that Logstash is running and healthy
  - From Kibana homepage: `Stack Monitoring -> Logstash (Overview) -> Nodes`
- Check the Logstash logs for any errors or warnings that might indicate a problem.
```
sudo nano /var/log/logstash/logstash-plain.log | grep -E "ERROR|WARN|EXCEPTION" | less
```
- Monitor Logstash throughput and queue size to ensure that it is keeping up with the incoming data.
  - Ensure Logstash monitoring data is enabled, if not add the following to the Logstash config file.
```
xpack.monitoring.enabled: true
xpack.monitoring.elasticsearch.hosts: ["http://localhost:9200"]
```
  - After monitoring is enabled, run the following command.
```
curl http://localhost:9600/_node/stats/pipeline?pretty
```
## Step 3: Check Fleet Servers
- Verify that Fleet is running and healthy.
```
curl -X GET "http://localhost:8220/fleet-server/health"
```
- Check the Fleet logs for any errors or warnings that might indicate a problem.
```
sudo nano /var/log/elastic/fleet-server/fleet-server.log | grep -E "ERROR|WARN|EXCEPTION" | less
```
- Monitor Fleet's ability to enroll agents and execute policies.
- Check policy execution.
```
curl -X GET "http://localhost:8220/fleet-server/stats/policy-execution
```
## Step 4: Check Agents and Beats
- Verify that all agents and beats are running and healthy.
- Check the logs for any errors or warnings that might indicate a problem.
```
sudo nano /var/log/<beat-name>/<beat-name>.log | grep -Ei 'error|warn|exception' | less
```
- Check that we are getting logs from clients with each type of beat deployed.
  - https://dragonfruit-01/ ---> the client you want to check ---> discover ---> agent.type: "winlogbeat" or agent.type: "filebeat" or agent.type: "endpoint" or agent.type: "metricbeat"
## Step 5: Check Kibana Instances
- Verify that all Kibana instances are running and healthy.
- Check the Kibana logs for any errors or warnings that might indicate a problem.
```
sudo nano /var/log/kibana/kibana.log | grep -Ei 'error|warn|exception' | less
```


