# CloudEagle DevOps Assignment - Part 2

**Candidate: V S Nikhil Bharadwaj Vuppalapati**

---

## What is in this Repository

This repository contains my solution for the CloudEagle DevOps Assignment Part 2, which covers the GCP infrastructure design for the sync-service Spring Boot application.

```
.
├── README.md            (this file)
├── INFRASTRUCTURE.md    (full written explanation of all design decisions)
└── architecture.svg     (architecture diagram — open in browser or any SVG viewer)
```

## Quick Summary

The infrastructure runs sync-service on GCP using Cloud Run for compute (auto-scaling, pay-per-use), MongoDB Atlas for the database (managed, same GCP region, VPC peered), and a layered security model with Cloud Armor, a Global Load Balancer, private subnets, GCP Secret Manager for secrets, and IAM service accounts with least privilege.

The observability stack uses Cloud Logging with structured JSON logs, Cloud Monitoring for metrics and uptime checks, and alerting via Slack and PagerDuty.

Estimated production cost at startup scale is approximately 100 to 120 dollars per month — significantly cheaper than running equivalent Compute Engine VMs while providing auto-scaling and zero infrastructure management overhead.

## How to Read This

Open INFRASTRUCTURE.md for the full explanation of every decision. Open architecture.svg in a browser to view the architecture diagram. Every component in the design is explained in plain language including why it was chosen over the alternatives.

---

*CloudEagle DevOps Assignment | Part 2 | V S Nikhil Bharadwaj Vuppalapati*
