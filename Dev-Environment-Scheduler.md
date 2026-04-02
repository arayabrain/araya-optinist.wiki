# Dev Environment Scheduler

Automatically starts and stops the development environment on a schedule to save costs (~46% reduction).

## Schedule

| | Start | Stop |
|---|---|---|
| **Monday – Friday** | 08:45 JST | 22:00 JST |
| **Saturday – Sunday** | Off | Off |

## What It Controls

| Resource | Start | Stop |
|---|---|---|
| RDS (MySQL) | Restore from snapshot | Delete (with final snapshot) |
| NAT instance | Start | Stop |
| Background service | Start | Stop |
| Premium instances | Start | Stop |
| Free tier ASG | Scale to 1 | Scale to 0 |
| Lambda schedules | Enable | Disable |
| CloudWatch alarms | Enable | Disable |

The ALB stays running at all times (~$16-22/month fixed cost).

## Manual Operations

```bash
# Start environment (weekends / after hours)
aws lambda invoke --function-name development-dev-scheduler \
  --payload '{"action":"start"}' --region ap-northeast-1 /dev/stdout

# Stop environment
aws lambda invoke --function-name development-dev-scheduler \
  --payload '{"action":"stop"}' --region ap-northeast-1 /dev/stdout

# Keep running past 22:00 (set override, max 12h)
aws lambda invoke --function-name development-dev-scheduler \
  --payload '{"action":"override","hours":3}' --region ap-northeast-1 /dev/stdout

# Check override status
aws ssm get-parameter --name /development/optinist/schedule-override \
  --query 'Parameter.Value' --region ap-northeast-1 --output text
```

## Key Details

- **RDS is destroyed nightly** (not just stopped) to avoid AWS's 7-day forced restart. Restored from snapshot each morning (~10-15 min).
- **Do not run `terraform apply` during off-hours** — Terraform will see the missing RDS and try to create an empty one.
- **Do not delete** the snapshot named `*-dev-scheduler` — it's the only copy of the database while the instance is down.
- **Verification rules** run 15 minutes after start/stop to automatically retry if the first attempt failed.
- **Override auto-expires** — no need to remember to turn it off.

## Architecture

- **Lambda:** `development-dev-scheduler` (Python, 900s timeout)
- **Triggers:** 4 EventBridge rules (start, stop, verify-start, verify-stop)
- **State:** SSM Parameter `/development/optinist/schedule-override`
- **Terraform:** Controlled by `enable_dev_schedule = true` in `development.tfvars`
- **Source:** `infrastructure/terraform/dev_scheduler_package/dev_scheduler.py`
- **Config:** `infrastructure/terraform/dev_schedule.tf`

## Detailed Documentation

- User guide: [`infrastructure/documentation/DEV_SCHEDULE_GUIDE.md`](https://github.com/arayabrain/araya-optinist/blob/develop-subscription/infrastructure/documentation/DEV_SCHEDULE_GUIDE.md)
- Technical review: [`infrastructure/terraform/reports/dev-scheduler-implementation-review.md`](https://github.com/arayabrain/araya-optinist/blob/develop-subscription/infrastructure/terraform/reports/dev-scheduler-implementation-review.md)
