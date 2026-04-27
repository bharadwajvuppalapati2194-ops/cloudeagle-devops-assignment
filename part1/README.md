# CloudEagle DevOps Assignment - Part 1

**Candidate: V S Nikhil Bharadwaj Vuppalapati**

---

## What is in this Repository

This repository contains my solution for the CloudEagle DevOps Assignment Part 1, which covers CI/CD pipeline design for the sync-service Spring Boot application.

```
.
├── README.md         (this file - overview and GitHub setup instructions)
├── DESIGN.md         (full design document covering all required topics)
└── Jenkinsfile       (complete Jenkins pipeline definition)
```

## Quick Summary

The sync-service is a Spring Boot backend that connects to MongoDB and runs on GCP VMs. This solution designs a complete Jenkins-based CI/CD pipeline that handles three environments (qa, staging, prod) safely.

Key decisions made:
- Branch-to-environment mapping using develop, staging, and main branches
- Three layers of protection against accidental production deployments
- Blue/Green deployment for production (zero downtime, instant rollback)
- Rolling deployment for QA and Staging (cost efficient)
- GCP Secret Manager for all credentials and secrets
- Automatic health check and rollback after every deployment

## How to Read This

Start with DESIGN.md for the full explanation of every decision. Then look at Jenkinsfile to see how those decisions are implemented in actual pipeline code.

---

*CloudEagle DevOps Assignment | Part 1 | V S Nikhil Bharadwaj Vuppalapati*
