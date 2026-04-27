# GCP Infrastructure Design for sync-service

**Prepared by: V S Nikhil Bharadwaj Vuppalapati**

---

## Overview

This document explains the complete infrastructure design for running the sync-service Spring Boot application on Google Cloud Platform. The design balances three things: reliability through auto-scaling, security through proper network isolation and secrets handling, and cost awareness for a startup environment.

Every component chosen here has a specific reason behind it, and cheaper alternatives are noted where relevant.

---

## 1. Compute Choice: Cloud Run

### Decision: Cloud Run over GKE and Compute Engine

For a startup running a Spring Boot service, Cloud Run is the right choice. Here is why each option was considered.

**Compute Engine (GCP VMs)**

Compute Engine means you manage the virtual machines yourself. You decide how many VMs to run, how to set up the operating system, how to handle updates, and how to scale. This is what the assignment currently uses. The problem is that when traffic is low, you are still paying for those VMs to sit idle. And when traffic spikes, scaling is slow because you have to wait for new VMs to start up.

For a startup with variable traffic patterns, paying for idle servers is wasteful.

**GKE (Google Kubernetes Engine)**

Kubernetes is a powerful container orchestration system, but it comes with a steep learning curve and significant overhead. Even the smallest GKE cluster has a control plane cost, and Kubernetes requires dedicated time to set up, maintain, and troubleshoot. For a single Spring Boot service at startup scale, Kubernetes is overkill. It makes sense when you have many services or complex orchestration needs.

**Cloud Run (Chosen)**

Cloud Run runs your Docker container and automatically scales based on incoming requests. When there is no traffic, it can scale down to zero or a minimum of one instance, costing almost nothing. When traffic increases, new instances start in seconds. You pay only for the actual CPU and memory used while handling requests.

For sync-service this means:

The service is packaged as a Docker container (which the Jenkins pipeline already builds). That container is pushed to GCP Artifact Registry. Cloud Run pulls the image and runs it. You define the minimum and maximum number of instances. For production the minimum is set to one to avoid cold starts, and the maximum is capped at ten to control cost during unexpected traffic spikes.

The auto-scaling requires no extra configuration or tools. It is built into Cloud Run entirely.

### Cloud Run Settings for Each Environment

For QA, the minimum instance count is set to zero because nobody minds a cold start in a testing environment, and cost is kept at nearly zero when developers are not using it.

For Staging, the minimum is one instance to match production behavior during testing.

For Production, the minimum is one and the maximum is ten. Memory is set to one gigabyte per instance and two vCPUs, which is appropriate for a Spring Boot service connecting to MongoDB.

---

## 2. MongoDB Hosting: MongoDB Atlas on GCP

### Decision: MongoDB Atlas over self-hosted MongoDB

Self-hosting MongoDB on GCP VMs means managing your own replication, backups, upgrades, failover, and monitoring. For a startup this is expensive in engineering time even if the VM cost looks cheaper.

MongoDB Atlas is a managed MongoDB service that runs on GCP infrastructure in the same region as your Cloud Run service. When hosted in the same GCP region, you can set up VPC Peering between your GCP VPC and the Atlas network. This means traffic between Cloud Run and MongoDB never leaves Google's private network and never touches the public internet.

The M10 cluster tier is recommended as the starting point. It gives you dedicated resources, replica sets for data redundancy, automated backups, and point-in-time recovery. When the application grows, Atlas scales vertically with a few clicks and no migration effort.

The connection from Cloud Run to Atlas goes through the VPC Connector into the private subnet, then through the VPC Peering connection to Atlas. The MongoDB URI (including username and password) is never stored in code or config files. It lives in GCP Secret Manager and is injected as an environment variable at runtime.

### Cost Note

The M10 Atlas cluster costs roughly 57 dollars per month. This is significantly cheaper than running and maintaining your own MongoDB replica set on GCP Compute Engine when you factor in the engineering time saved.

---

## 3. Networking: VPC, Subnets, and Ingress

### VPC Setup

A single custom VPC named sync-vpc is created with the CIDR range 10.0.0.0/16. This gives plenty of room for future services.

Inside this VPC there are two subnets.

The public subnet at 10.0.1.0/24 is where the Cloud Run VPC Connector lives. Traffic from Cloud Run that needs to reach private resources goes through this connector.

The private subnet at 10.0.2.0/24 has no external IP addresses. Secret Manager access, internal tooling, and other private services live here. This subnet has no route to the public internet except through Cloud NAT.

### Ingress Path

The path for a request coming from a user is as follows.

A user makes an HTTPS request to the service URL. The request hits Cloud Armor first, which is GCP's web application firewall. Cloud Armor blocks common attack patterns like SQL injection, cross-site scripting, and known malicious IP ranges. It also provides DDoS protection.

After Cloud Armor, the request reaches the GCP Global Load Balancer. The load balancer terminates the SSL connection, meaning it handles the HTTPS certificate so your application only sees plain HTTP internally. The load balancer forwards the request to the Cloud Run service.

Cloud Run handles the request using whichever container instance is available. If all instances are busy and the request count exceeds capacity, Cloud Run automatically starts new instances to handle the load.

### Cloud NAT

The private subnet has no public IP addresses. But sometimes containers need to reach the internet for things like pulling time zone data, making outbound API calls, or reaching package repositories during startup.

Cloud NAT (Network Address Translation) sits at the VPC level and gives the private instances a way to make outbound internet requests without giving them public IP addresses. Inbound connections from the internet to the private subnet are still blocked.

### Firewall Rules

Only two ingress rules exist on this VPC. The first allows the Load Balancer to reach Cloud Run on port 8080. The second allows Cloud Run instances to reach the MongoDB Atlas peering connection on the MongoDB port. All other ingress traffic is denied by default.

---

## 4. Secrets and IAM

### Secret Manager

GCP Secret Manager stores every sensitive value that the application needs at runtime.

The secrets stored are: the MongoDB connection URI for each environment, any external API keys the service uses, and the JWT signing key if the service does authentication.

Each secret has a name that includes the environment. For example mongo-uri-qa, mongo-uri-staging, and mongo-uri-prod are three separate secrets. The Cloud Run service in each environment is only given permission to read its own environment's secret. The production Cloud Run service cannot read the QA secret.

When Cloud Run starts a new container instance, it automatically reads the relevant secrets from Secret Manager and makes them available as environment variables. The Spring Boot application reads them using standard environment variable configuration. The actual secret values never appear in the Dockerfile, in the deployment command, in logs, or in source code.

### IAM Service Account

Cloud Run runs using a dedicated service account named sync-service-runner. This service account has only the exact permissions it needs and nothing else. This is called the principle of least privilege.

The permissions granted to this service account are: read access to the specific Secret Manager secrets for its environment, write access to Cloud Logging so it can send logs, write access to Cloud Monitoring for metrics, and read access to the GCP Artifact Registry to pull Docker images.

It does NOT have permissions to create or delete cloud resources, to access other services' secrets, or to modify IAM policies. If the application were ever compromised, the attacker would have very limited access to the GCP project.

The Jenkins pipeline runs using a separate service account named jenkins-deployer. This account has permissions to push Docker images to Artifact Registry and to deploy new revisions of the Cloud Run service. It does not have access to the application secrets.

---

## 5. Logging and Monitoring

### Structured Logging with Cloud Logging

The Spring Boot application is configured to output logs in structured JSON format. Each log entry includes the log level, the timestamp, the message, the trace ID (for tracking a single request through the system), and the environment name.

Cloud Logging automatically collects these JSON logs from Cloud Run containers without any additional agent or configuration. The logs are searchable and filterable in the GCP Console. You can search for all errors from the last hour, filter by a specific trace ID to see everything that happened during one request, or see logs from a specific Cloud Run instance.

Log retention is set to 30 days for QA and Staging, and 90 days for Production. Logs older than retention limits are automatically deleted to control storage costs.

### Cloud Monitoring Metrics

Cloud Run automatically reports the following metrics to Cloud Monitoring without any configuration: request count, request latency (p50, p95, p99 percentiles), container instance count, CPU utilization per instance, and memory utilization per instance.

These metrics are visible in the GCP Monitoring dashboard. A custom dashboard is created for sync-service that shows all these metrics in one view so the team can see the health of the service at a glance.

### Alerting

Three alerting policies are configured.

The first alert fires if the p99 request latency goes above two seconds for more than five minutes. This means one percent of requests are taking longer than two seconds, which indicates a performance problem.

The second alert fires if the error rate (5xx HTTP responses) goes above one percent of total requests. This catches situations where the application is crashing or failing to handle requests.

The third alert fires if Cloud Run scales to more than eight instances. The maximum is ten, so this gives the team a warning before the cap is hit and requests start being rejected.

All three alerts send notifications to a Slack channel and also to PagerDuty for after-hours incidents.

### Uptime Checks

Cloud Monitoring is configured to make a request to the service health endpoint at /actuator/health every minute from multiple GCP regions. If the health check fails from two or more regions, an alert fires immediately. This catches situations where the service is down but no other metric has triggered yet.

---

## 6. Cost Estimate for Startup Scale

This estimate is for the Production environment at moderate traffic. QA and Staging are much cheaper because they run at minimum capacity.

Cloud Run at low to moderate traffic (around one million requests per month at typical response times) costs approximately 15 to 25 dollars per month. When traffic is low, only one instance runs.

MongoDB Atlas M10 cluster costs approximately 57 dollars per month.

Cloud Load Balancer costs approximately 18 dollars per month for the forwarding rule plus a small amount per gigabyte of traffic.

Cloud Armor costs approximately 5 dollars per month for the basic tier.

Cloud NAT costs a small amount based on traffic volume, typically 1 to 5 dollars per month.

Secret Manager costs a fraction of a dollar per month for typical usage.

Cloud Logging, Monitoring, and Artifact Registry are included in the free tier for the usage levels expected here.

The total estimated monthly cost for Production is approximately 100 to 120 dollars per month at startup scale. This is significantly less than running three Compute Engine VMs (which would cost around 200 dollars per month for equivalent resources) while providing auto-scaling, managed infrastructure, and less operational overhead.

---

## 7. Key Architecture Decisions Summary

The three most important decisions in this design and the reason behind each one:

Cloud Run over Compute Engine: auto-scaling with zero effort and pay-per-use pricing eliminates the waste of idle VMs. At startup scale this saves money and engineering time.

MongoDB Atlas over self-hosted MongoDB: the operational cost of running your own MongoDB replica set (backups, upgrades, failover testing) is high in engineering time. Atlas eliminates this for a predictable monthly fee.

Secret Manager over environment variables in config: putting secrets in Secret Manager means they are encrypted at rest, access is audited, and rotating a secret (for example after a security incident) requires only updating the secret value in one place. The application picks up the new value on next deployment without any code changes.

---

*Document prepared for CloudEagle DevOps Assignment Part 2*  
*Author: V S Nikhil Bharadwaj Vuppalapati*
