---
name: harden-server
description: Use to check NovaPay's old payouts server (novapay-payouts-legacy) and the novapay-api function against specs/security-rules.md (Sam Okafor's rules), and to fix the gaps with the human's OK - one change per OK, each proven and written down in ops/CHANGES.md.
---

# Harden the old payouts server and the API

Sam's page has six rules. Rules 1-5 are checks on AWS; rule 6 (every change approved and written down) is how this
skill works. Nothing changes without the human's OK, and one OK covers one change only.

Before any `aws` command: `export PATH="$HOME/.local/bin:$PATH"` (or call `~/.local/bin/aws`). Mask 12-digit account
IDs as `********NNNN`. Never print a secret.

## 1. Read the rules
Read `POLICY.md`, `CLAUDE.md` ("## Security rules (Sam Okafor)") and `specs/security-rules.md`. If
`ops/SECURITY-CHECK.md` and `ops/CHANGES.md` exist, read them too: they say what was found and fixed before.

## 2. Check, read only
Wake the server only if it is stopped (SSM cannot reach a stopped server):
```bash
aws ec2 describe-instances --filters "Name=tag:Name,Values=novapay-payouts-legacy" "Name=tag:project,Values=novapay" \
  --query 'Reservations[0].Instances[0].[InstanceId,State.Name,PublicIpAddress,SecurityGroups[0].GroupId]' --output text
novapay legacy start      # only if the state above is "stopped"
aws ssm describe-instance-information --filters "Key=InstanceIds,Values=<id>" \
  --query 'InstanceInformationList[0].PingStatus' --output text      # Online = ready
```
Then use the **security-reviewer** agent (read only) and wait for its full answer. It reports one line per check,
GAP or OK, with the proof:

| Check | Rule | Read-only command | OK when |
|---|---|---|---|
| SSH | 1 | `aws ec2 describe-security-group-rules --filters Name=group-id,Values=<sg> --query 'SecurityGroupRules[?!IsEgress && FromPort==\`22\`]'` and SSM `hostname` | `[]`, and SSM still answers `Success` |
| Root login | 2 | SSM `sudo sshd -T \| grep -i permitrootlogin` | `permitrootlogin no` |
| Admin page | 3 | same rules query with `FromPort==\`8081\``; `curl -s -m 5 -o /dev/null -w '%{http_code}' http://<public ip>:8081` | `[]`, and curl times out (`000`), no `401` |
| Log retention | 4 | `aws logs describe-log-groups --log-group-name-prefix /aws/lambda/novapay --query 'logGroups[].[logGroupName,retentionInDays]' --output text` | `novapay-api 30`, no group shows `None` |
| API alarm | 5 | `aws cloudwatch describe-alarms --query "MetricAlarms[?MetricName=='Errors' && Dimensions[?Value=='novapay-api']].AlarmName"` | one alarm (`novapay-api-errors`) |

Rule 3 also covers the receipts bucket (`novapay-receipts-<account>`). Its bucket policy is a separate change for Sam
Okafor: report it, never read a receipt, and do not fold it into the admin-page change.

SSM commands leave a record in Run Command history: give each a `--comment` that says it is read only.

## 3. Plan
One change per GAP, each with the exact command, a **Check** and an **Undo** (the ones that worked for us):

| Change | Do | Check | Undo |
|---|---|---|---|
| 1 - SSH port 22 | `aws ec2 revoke-security-group-ingress --group-id <sg> --security-group-rule-ids <22 rule id>` | no port 22 rule; SSM `hostname` = `Success` | `authorize-security-group-ingress ... FromPort=22,ToPort=22,IpRanges=[{CidrIp=0.0.0.0/0,Description=ssh}]` |
| 2 - root login | SSM: `cp -p /etc/ssh/sshd_config.d/00-legacy.conf /root/00-legacy.conf.bak && sed -i 's/^PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config.d/00-legacy.conf && sshd -t && systemctl restart sshd`, then `/opt/novapay/report.sh` | `sshd -T` shows `permitrootlogin no`; `/novapay/legacy/heartbeat` updated | copy the `.bak` back, `sshd -t`, restart sshd |
| 3 - admin page 8081 | `aws ec2 revoke-security-group-ingress --group-id <sg> --security-group-rule-ids <8081 rule id>` | no port 8081 rule; curl from outside times out | `authorize-security-group-ingress ... FromPort=8081 ... Description=admin` |
| 4 - API logs 30 days | `aws logs put-retention-policy --log-group-name /aws/lambda/novapay-api --retention-in-days 30` | `describe-log-groups` shows `30` | `aws logs delete-retention-policy --log-group-name /aws/lambda/novapay-api` (expired logs cannot come back) |
| 5 - API error alarm | `aws cloudwatch put-metric-alarm --alarm-name novapay-api-errors --namespace AWS/Lambda --metric-name Errors --dimensions Name=FunctionName,Value=novapay-api --statistic Sum --period 60 --evaluation-periods 1 --threshold 1 --comparison-operator GreaterThanOrEqualToThreshold --treat-missing-data notBreaching --tags Key=project,Value=novapay Key=managed-by,Value=hand` | `set-alarm-state --state-value ALARM --state-reason "Test for Sam's rule 5"`, read back `ALARM` | `aws cloudwatch delete-alarms --alarm-names novapay-api-errors` |

Get the rule IDs with `aws ec2 describe-security-group-rules --filters Name=group-id,Values=<sg>`. Say who approves
each change (POLICY.md section 6): Sam Okafor for 1-3 (security, anything public), Priya Raman for 4-5 (logs,
alarms). None may stop the 18:00 payouts: do server changes before 17:30 CT or after the run.

## 4. Wait for the OK
Show the plan and stop. One change per OK, never more: an OK for change 1 is not an OK for change 2. If the human
says "stop", stop.

## 5. Fix, one change at a time
Use the **infra-engineer** agent for the approved change only: server changes through SSM (`ssm-inventory` skill),
everything else with the AWS CLI. Wake the server again first if it has stopped itself (30 idle minutes). If a
command fails, stop and report; never find another way around it. A transient failure may be retried once (for
example `report.sh` failing with `Invalid endpoint: https://ssm..amazonaws.com` right after the server wakes).

## 6. Verify
Run the change's **Check** from step 3 and show the line of output that proves it. Rule 3 is proven from outside
(curl from this computer, 5-second limit). Then `novapay status`: the Security and Checkout rows should turn green
(Security stays red while the receipts bucket is public). If the check fails, say so and offer the Undo.

## 7. Write it down
One line per change in `ops/CHANGES.md` (create it with `# Changes - hardening from Sam's rules`):
```
<YYYY-MM-DD> · Change N - <what> · Rule N · Proof: <the proof in a few words> · Approved by: <who>, OK given in HQ
```
Commit and push only when the human asks, with GH_TOKEN through a temporary GIT_ASKPASS helper (never shown, never
saved in `.git/config`). When nothing changed, write nothing and commit nothing.

Always end the run with exactly these lines and nothing after them:
```
Harden-server report
Checks: <how many>
Gaps found: <how many>
Changed: <each change, or nothing>
Nothing left to change.
```
The last line is exactly `Nothing left to change.` when no gap is left, or `Waiting for your OK.` when one is.
