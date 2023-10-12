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
- Monitor Logstash throughput and queue size to ensure that it is keeping up with the incoming data.
  - Ensure Logstash monitoring data is enabled, if not add the following to the Logstash config file.
  - After monitoring is enabled, run the following command.
## Step 3: Check Fleet Servers
- Verify that Fleet is running and healthy.
- Check the Fleet logs for any errors or warnings that might indicate a problem.
- Monitor Fleet's ability to enroll agents and execute policies.
- Check policy execution.
## Step 4: Check Agents and Beats
- Verify that all agents and beats are running and healthy.
- Check the logs for any errors or warnings that might indicate a problem.
- Check that we are getting logs from clients with each type of beat deployed.
## Step 5: Check Kibana Instances
- Verify that all Kibana instances are running and healthy.
- Check the Kibana logs for any errors or warnings that might indicate a problem.


