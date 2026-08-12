# AWS Internship Project

An AWS Free Tier-focused internship project that demonstrates a production-minded single-instance web deployment: custom VPC networking, EC2 hosting, private S3 storage, least-privilege IAM, CloudWatch monitoring, SNS alerting, EBS backup, budgets, and access-log analysis.

## Included deliverables

- **Project documentation:** `AWS_Internship_Project_Documentation.docx`
- **Presentation:** `AWS_Internship_Project_Presentation.pptx`
- **Architecture:** `diagram/architecture.svg`
- **IAM policies and role trust policy:** `iam/`
- **EC2 setup and AWS CLI references:** `scripts/`
- **Synthetic web-access dataset and analyzer:** `dataset/`
- **5–10 minute video narration outline:** `video_narration_script.md`

## Run the log analysis

```bash
python3 scripts/analyze_logs.py dataset/web-access-logs.csv
```

## AWS cost safety

Use only one eligible micro EC2 instance and avoid NAT Gateways, load balancers, RDS, and Auto Scaling. Configure Budgets before deployment and terminate unused resources after the demonstration.

## Architecture

The project uses an IAM-managed administrator to operate a custom VPC containing a public EC2 web server. The instance receives only a scoped IAM role to access its S3 bucket; CloudWatch and SNS provide operational visibility, while an EBS snapshot supplies recovery evidence.
