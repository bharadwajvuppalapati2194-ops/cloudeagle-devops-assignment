# CI/CD Pipeline Design for sync-service

**Prepared by: V S Nikhil Bharadwaj Vuppalapati**

---

## Overview

This document explains the complete CI/CD pipeline design for the sync-service, which is a Spring Boot application connected to MongoDB and deployed on GCP virtual machines. The pipeline is built using Jenkins and covers three environments: qa, staging, and production.

The goal is to make deployments safe, repeatable, and easy to understand. Every decision here is made to avoid accidents, reduce downtime, and make the life of the development team easier.

---

## 1. Branching Strategy

### Branch Structure

The repository follows a straightforward branch model with three long-lived branches, each mapped directly to one environment.

```
main          ---->   Production (prod)
staging       ---->   Staging environment
develop       ---->   QA environment
```

Feature work always starts from the develop branch. Developers create short-lived feature branches named like `feature/your-feature-name` or bugfix branches named like `bugfix/fix-description`. These branches are created from develop and merged back into develop via a pull request after code review.

When QA signs off, develop gets merged into staging. Once staging is verified, staging gets merged into main. Main is the only branch that triggers a production deployment.

### How Branches Map to Environments

```
developer creates feature/login-fix  (branched from develop)
        |
        v
pull request into develop   --> Jenkins runs build + tests only, no deployment
        |
developer gets approval and merges
        v
develop branch  --> Jenkins auto deploys to QA
        |
manual merge after QA team approval
        v
staging branch  --> Jenkins auto deploys to Staging
        |
manual merge with required senior engineer approval
        v
main branch  --> Jenkins waits for manual approval, then deploys to Production
```

### How We Avoid Accidental Production Deployments

Three layers of protection are in place.

**Layer 1 - Branch Protection Rules in GitHub**

The main branch is protected. Direct pushes to main are completely blocked. The only way code reaches main is through a pull request. That pull request requires at least one senior engineer to approve it before it can be merged.

**Layer 2 - Jenkins Branch Check**

The Jenkins pipeline checks which branch triggered the build at the very beginning. If the branch is not main, the production deployment stage does not run at all. QA and Staging deployments only happen from their respective branches.

**Layer 3 - Manual Approval Gate in Jenkins**

Even after a merge to main passes all tests, Jenkins pauses at a manual approval step. A human must log into Jenkins and click Approve before the production deployment actually executes. This is the final checkpoint and gives the team a chance to stop a deployment if something looks wrong last minute.

---

## 2. Jenkins Pipeline

### What Happens on a Pull Request

When a developer opens a pull request, Jenkins automatically picks it up through a GitHub webhook. The pipeline runs only the following steps:

It compiles the code to make sure there are no build errors. Then it runs all unit tests. Then it runs a static code analysis check. It does NOT deploy anywhere. The result is reported back to the pull request as a green check or a red failure. The pull request cannot be merged if tests are failing.

This keeps broken code from ever reaching any environment.

### What Happens on a Merge

When code is merged into develop, staging, or main, the full pipeline runs in these stages:

**Stage 1 - Checkout**
Jenkins pulls the latest code from the branch that was just updated.

**Stage 2 - Build**
Maven compiles the Spring Boot application and packages it into a JAR file using the command `mvn clean package -DskipTests`.

**Stage 3 - Test**
All unit tests and integration tests run using `mvn test`. If any test fails the pipeline stops immediately and sends a Slack notification so the team knows right away.

**Stage 4 - Code Quality Check**
A static code analysis tool like SonarQube or Checkstyle scans the code for common bugs, security issues, and code style violations.

**Stage 5 - Build Docker Image**
A Docker image is built from the JAR file. The image is tagged using the git commit hash and the environment name to make it uniquely identifiable. For example the tag might look like `sync-service:qa-a3f5c7b` where a3f5c7b is the short commit hash.

**Stage 6 - Push to GCP Artifact Registry**
The Docker image is pushed to GCP Artifact Registry so it can be pulled by any VM during deployment.

**Stage 7 - Deploy to Target Environment**
The pipeline SSH connects to the target VMs and pulls the new Docker image. For production, this stage is preceded by a manual approval step inside Jenkins where a human must click Approve. For QA and Staging it deploys automatically.

**Stage 8 - Health Check**
After deployment, Jenkins calls the Spring Boot Actuator health endpoint at `/actuator/health`. If the endpoint returns a 200 OK status and the application reports itself as UP, the deployment is considered successful. If the health check fails after a short wait period, automatic rollback is triggered.

**Stage 9 - Notify**
Jenkins sends a Slack message or email with the pipeline result, the environment that was deployed, and the commit hash. This way the whole team is always aware of what is running where.

### Rollback Strategy

Before every deployment Jenkins records the Docker image tag that is currently running on the VMs. This is stored as a variable called PREVIOUS_IMAGE.

If the health check after deployment fails, Jenkins automatically runs the deployment script again using PREVIOUS_IMAGE instead of the new image. The old version is back up and serving traffic within a couple of minutes without any human intervention needed.

For production specifically, if the automated rollback also fails, Jenkins sends an urgent priority alert and the on-call engineer takes over manually.

A manual rollback can also be triggered anytime by running a parameterized Jenkins job where you simply enter any previous image tag you want to restore.

---

## 3. Configuration Management

### Environment Specific Configs

Spring Boot natively supports the concept of profiles. The application has one base config file that contains settings shared across all environments, and one override file for each environment.

```
src/main/resources/
    application.yml           (shared defaults for all environments)
    application-qa.yml        (settings that override defaults for QA)
    application-staging.yml   (settings that override defaults for Staging)
    application-prod.yml      (settings that override defaults for Production)
```

The Jenkins deployment script sets the active Spring profile by passing an environment variable when the application starts on the VM. For production it sets `SPRING_PROFILES_ACTIVE=prod`. Spring Boot automatically reads the right config file based on this value.

Things like log levels, thread pool sizes, timeouts, retry counts, and non-sensitive feature flags live in these config files. They are stored in the git repository, which means they are version controlled and auditable. Anyone on the team can see what the production config looks like.

### Secrets Handling

Secrets like MongoDB passwords, API keys, and JWT signing keys are never stored in the git repository. Not even in encrypted form inside the repo. They live entirely outside of source control.

For GCP deployments, GCP Secret Manager is the central store for all secrets. Each secret has an environment-specific name. For example, the MongoDB connection string for production is stored as a secret named `mongo-uri-prod`. The Jenkins deployment pipeline, running with a GCP service account that has been granted read access to the correct secrets, fetches these secrets at deploy time and injects them as environment variables into the application container.

For local development, developers use a `.env` file that is listed in `.gitignore`. This file is never committed.

Jenkins itself stores the GCP service account key and any other CI credentials using Jenkins Credentials Manager, which encrypts them at rest and never exposes them in build logs.

---

## 4. Deployment Strategy

### Chosen Strategy: Blue/Green Deployment

Blue/Green deployment is the chosen approach for the staging and production environments. Here is what it means in plain language.

At any given time, there are two identical sets of VMs. One set, which we call Blue, is currently live and receiving all real user traffic through the GCP load balancer. The other set, which we call Green, is idle and either running the previous version or has been stopped.

When a new deployment is triggered:

The new version of the application is deployed to the Green VMs. Health checks run on Green to confirm the application started correctly and is responding. Once Green passes all health checks, the GCP load balancer is updated to send all traffic to Green instead of Blue. At this point Green becomes the live environment. Blue is now idle and becomes the standby for the next deployment. The next time a deployment runs, the roles flip and Blue becomes the target.

If something goes wrong after the traffic switch, rolling back is instant. The load balancer is switched back to Blue. No rebuilding, no restarting, just a configuration change. Users experience no downtime during rollback.

### Why Blue/Green Instead of Rolling or Recreate

**Why not Rolling Deployment?**

Rolling deployment updates VMs one at a time while keeping others on the old version. During the rollout there is a window where some VMs run the old code and some run the new code simultaneously. For a service like sync-service that connects to MongoDB, this mixing of versions can cause subtle bugs if the new version changes how data is written or read. The risk of version inconsistency on a data-heavy service is high enough that Rolling is not the right fit here.

**Why not Recreate Deployment?**

Recreate shuts down all running instances first and then starts the new version. This causes downtime, sometimes only a minute or two but still downtime. For a production service that external systems or users depend on, any downtime is unacceptable. Recreate is only used in development or very low priority environments.

**Why Blue/Green is the right choice**

It gives us zero downtime, zero version mixing during deployment, and instant rollback capability. The only extra cost is running double the VMs during the deployment window. For production this tradeoff is completely worth it.

For the QA environment, a simple Rolling deployment is used because downtime on QA is acceptable and it saves the cost of running double the VMs for an environment that developers use internally.

### Zero Downtime in Practice

The GCP load balancer is configured with health check probes pointing to the Spring Boot Actuator endpoint at `/actuator/health`. The load balancer only sends traffic to instances that are passing health checks.

When Green VMs start up with the new version, they go through a warm-up period. The load balancer detects them as unhealthy until the application is fully initialized. Only after the application reports itself as UP does the load balancer start routing traffic to those instances.

The actual switch from Blue to Green at the load balancer level takes only a few seconds. From the user or client perspective there is no interruption.

---

## 5. Summary

This pipeline is built around one core principle: make it easy and fast to deploy to lower environments, and make it careful and protected when deploying to production.

Developers can push feature branches freely, run tests quickly through PR checks, and get rapid feedback from Jenkins. As code moves up through the environments it encounters more gates: automated test gates, manual approval gates, and health check gates after every deployment.

The combination of branch-based environment mapping, Blue/Green deployments, GCP Secret Manager for credentials, and automatic rollback on health check failure creates a pipeline where the team can move fast without the fear of breaking production.

---

*Document prepared for CloudEagle DevOps Assignment Part 1*  
*Author: V S Nikhil Bharadwaj Vuppalapati*
