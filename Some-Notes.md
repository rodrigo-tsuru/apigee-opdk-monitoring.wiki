# TCP Ports
Management Server: 8080
Router: 8081
Message Processor: 8082
Cassandra (jolokia listener): 8778

## apigee-cassandra:
jolokia agent installed/active by default, so you can call some jmx beans:

curl http://localhost:8778/jolokia/read/org.apache.cassandra.metrics:type=ClientRequest,scope=Read,name=Latency
curl http://localhost:8778/jolokia/read/org.apache.cassandra.metrics:type=ClientRequest,scope=Write,name=Latency
curl http://localhost:8778/jolokia/read/java.lang:type=Memory/HeapMemoryUsage
curl http://localhost:8778/jolokia/read/org.apache.cassandra.metrics:type=Compaction,name=PendingTasks

## edge-router:
curl http://localhost:8081/v1/servers/self/up
curl http://127.0.0.1:8081/v1/server/metrics?type=influxdb
curl http://127.0.0.1:9080/hmstatus?format=influxdb
curl http://127.0.0.1:9091/upstream/metrics

## edge-message-processor
curl http://localhost:8082/v1/servers/self/up
curl http://127.0.0.1:8082/v1/server/metrics?type=influxdb&modified_since=60


## apigee-management-server
curl http://localhost:8080/v1/servers/self/up
curl http://127.0.0.1:8080/v1/server/metrics?type=influxdb&modified_since=60