# Healthchecker 

## Mission
A health checker is an application (service) that runs inside each Virtual Machine representing the task in TENETA.

The mission of the health checker is to prove the performance appropriateness of the computing resources:
1. CPU threads
2. CPU performance
3. RAM amount
4. RAM performance
5. Storage volume
6. Storage performance:
 - Throughput
 - IOPS
7. Network throughput

 that are provided by Provider.


***

## How Healthchecker acts

1. Right after Virtual Machine (VM) starts, the health checker starts and creates a key pair:
 - Public key
 - Private key
2. Health checker makes the request to the Decentralized Cloud Provider service, that is running on the host machine and PUT the info:
 - Public key
 - Timestamp
3. Health checker process the benchmark (CPU, RAM, Storage, Network [, GPU]) and keeps the result in the memory.
4. Health checker starts to listen to the TCP port #??? for the path (Health Checker Endpoint) = Public key.
5. When Decentrilezed Cloud Providers Validators (DCPV) make GET request to the Health Checker Endpoint, the service will take the benchmark result from the memory, add a Timestamp, and sign it with a Private key (Public Key enough to validate the sign). The signed result is provided to the requester (DCPV).


***
## Avoid fake performance indicator 
Let's imagine, that a Decentralized Cloud Provider (host for VM) can dynamically change the dedicated performance for each VM.
To avoid fake results of Benchmarks, the Healthchecker process Benchmark randomly in time during setted period of time: Once per 10 minutes. This result is kept in memory and is ready to be provided to DCPV by the request.
