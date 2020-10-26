apigee-cassandra:
jolokia agent installed/active by default, so you can call some jmx beans:

curl http://localhost:8778/jolokia/read/org.apache.cassandra.metrics:type=ClientRequest,scope=Read,name=Latency
curl http://localhost:8778/jolokia/read/org.apache.cassandra.metrics:type=ClientRequest,scope=Write,name=Latency
curl http://localhost:8778/jolokia/read/java.lang:type=Memory/HeapMemoryUsage
curl http://localhost:8778/jolokia/read/org.apache.cassandra.metrics:type=Compaction,name=PendingTasks