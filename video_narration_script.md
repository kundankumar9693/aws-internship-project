# AWS Internship Project — Video Narration Script

Target length: ~7 minutes. Pair with `AWS_Internship_Project_Presentation.pptx` (10 slides).
Read at a natural pace (~130 wpm); each block below is timed to roughly match its slide.

---

### Slide 1 — Title (0:00–0:25)

"Hi, I'm going to walk you through my AWS Internship Project — a moderate-complexity, Free
Tier-safe cloud environment that covers networking, compute, storage, identity, monitoring,
backup, and cost control, all in one end-to-end build."

---

### Slide 2 — The Problem (0:25–1:05)

"The starting point for this project is simple: just launching an EC2 instance isn't a real
cloud deployment. A production-minded setup also needs six things — network isolation, so
resources aren't wide open to the internet; least-privilege identity, so nothing has more
access than it needs; separation between compute and storage; monitoring and alerting so you
know when something breaks; backup for recovery; and cost visibility so you don't blow past
Free Tier limits without noticing. This project was built to demonstrate all six in a single
workflow."

---

### Slide 3 — Project Objectives (1:05–1:50)

"Concretely, the objectives were: launch a custom VPC with a public subnet, internet gateway,
and route table; deploy a Free Tier EC2 instance running a small demo web app; set up IAM
users, groups, and a scoped EC2 instance role — notably, with no hardcoded access keys anywhere;
use S3 for assets and log archival; configure CloudWatch alarms with SNS email alerts; take an
EBS snapshot backup with a documented restore plan; enforce cost control with tags, Budgets, and
a cleanup checklist; and finally, analyze a sample dataset of web access logs to show a bit of
practical data work on top of the infrastructure."

---

### Slide 4 — Project Scope (1:50–2:25)

"To keep this Free Tier-safe, I deliberately scoped some things out. In scope: one VPC, one EC2
instance, an S3 bucket, CloudWatch alarms, an EBS snapshot, and a budget alert. Out of scope:
anything that tends to generate real cost risk — a NAT Gateway, an Application Load Balancer,
RDS, Auto Scaling, or Kubernetes. None of those are needed to demonstrate the core concepts, and
leaving them out keeps this squarely inside Free Tier limits."

---

### Slide 5 — Architecture Overview (2:25–3:20)

"Here's how it all fits together. An IAM user — never the root account — signs in and works
inside a custom VPC with a public subnet and an internet gateway. Inside that subnet sits the
EC2 instance running the web app, protected by a security group that only allows SSH from my own
IP and HTTP from anywhere for demo access. The EC2 instance uses an IAM instance role — not
hardcoded credentials — to read and write a single S3 bucket for assets and log archiving. In
parallel, CloudWatch collects CPU and status-check metrics, triggers alarms, and pushes them to
an SNS topic that emails me directly. An EBS snapshot gives me a backup of the root volume, and
AWS Budgets watches spend across every tagged resource."

---

### Slide 6 — Implementation Plan (3:20–4:10)

"I built this in six phases. Phase one is the IAM foundation — MFA on root, groups, and
least-privilege policies. Phase two is networking — the VPC, subnet, internet gateway, and route
table. Phase three is compute — launching EC2, installing the web server, and deploying the demo
site. Phase four is storage — the S3 bucket and the EBS snapshot. Phase five is monitoring and
cost — CloudWatch alarms, SNS, and Budgets. And phase six is analysis and validation — running
the log analysis script, confirming IAM denies access it shouldn't have, and cleaning up unused
resources."

---

### Slide 7 — Monitoring, Alerts & Cost Control (4:10–5:00)

"Zooming into monitoring for a second: EC2 metrics feed into CloudWatch alarms, which publish to
an SNS topic, which sends me an email. I set two alarms — CPU utilization above 70% for five
minutes, which would catch runaway load, and a status-check failure, which would catch the
instance or the underlying system going down. On the cost side, I set an AWS Budget to alert at
20% and 60% of a $5 monthly cap, scoped to this project's tags, and I made sure every resource is
tagged so cleanup is easy. And again — no NAT Gateway, ALB, RDS, or Auto Scaling anywhere, since
those are the services most likely to generate surprise charges."

---

### Slide 8 — Sample Dataset & Log Analysis (5:00–5:50)

"For the analytical piece, I generated a synthetic dataset of 600 web access log rows — timestamp,
IP, method, path, status code, bytes, and user agent — meant to simulate a week of traffic to the
demo site. I wrote a small Python script that answers four questions from that data: which pages
get the most traffic, how many requests come back as client or server errors, what the peak
traffic hour looks like, and how many unique visitors there are. On this run: /index.html was the
top page with 155 hits, there were 73 four-hundred-level errors and 5 five-hundred-level errors,
the peak hour was noon with 254 requests, and there were 40 unique visitor IPs."

---

### Slide 9 — Deliverables & Free Tier Safety (5:50–6:35)

"Putting it all together, the deliverables are: full documentation, an architecture diagram, IAM
evidence, screenshots of the VPC, EC2, and S3 setup, the dataset and analysis output, proof of
the CloudWatch alarms, SNS subscription, snapshot, and budget alert, and this video. And running
through the Free Tier safety checklist — only one micro instance running, no NAT Gateway, ALB, or
RDS anywhere, S3 kept to small demo files, CloudWatch log ingestion kept minimal, just one demo
snapshot, the budget alert confirmed, everything tagged, and the billing dashboard checked
regularly. That's the discipline that keeps this project genuinely free to run."

---

### Slide 10 — Closing (6:35–7:00)

"So that's the project end to end — a Free Tier-safe AWS environment that ties together
networking, identity, compute, storage, monitoring, backup, and cost control in one coherent
build. Thanks for watching — happy to answer any questions."

---

## Recording notes

- Screen-record the live AWS console alongside slides 5–9 if you want to show real evidence
  (VPC diagram, CloudWatch alarm screen, S3 bucket, Budgets page) rather than just narrating
  over static slides — this satisfies deliverable #12 more convincingly than slides alone.
- Suggested tools: OBS Studio, Loom, or QuickTime screen recording (Mac) / Xbox Game Bar (Windows).
- Keep each slide on screen for roughly the time noted above; pause slightly longer on the
  architecture diagram (slide 5) since it carries the most information.
