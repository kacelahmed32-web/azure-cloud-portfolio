# Azure Monitoring and Troubleshooting Lab Design

> Status: concept study, design, and scenario exercise completed with a mentor. It has not yet been executed in a live Azure subscription.

## Objective

Investigate a slow website using Azure Monitor metrics, logs, alerts, and the Activity Log without making blind changes.

## Concepts Studied

- **Metrics** are numerical measurements over time, such as CPU, memory, disk activity, and request count.
- **Logs** record events and errors, such as application failures and sign-in attempts.
- **Azure Monitor** collects and analyzes metrics and logs.
- **Log Analytics** stores and queries log data.
- **Alerts** notify the team when a metric or log condition crosses a threshold.
- **Activity Log** records administrative operations, such as deleting a VM or changing network settings.

## Scenario

Customers report that a website is slow.

Observed evidence:

- VM CPU utilization is 95%.
- Application logs contain errors.
- Network settings were changed one hour before the incident.

## Investigation Plan

1. **Check metrics** to measure the size and start time of the problem.
2. **Check logs** to identify the application or system error.
3. **Check Activity Log** to see exactly what changed, who changed it, and when.
4. **Compare the change with the incident timeline** before deciding whether it caused the problem.
5. **Preserve evidence** such as relevant metrics, log queries, timestamps, and configuration details.
6. **Apply the smallest safe fix**. Revert the network change only if evidence shows it caused or contributed to the incident.
7. **Verify recovery** by checking website response time, CPU, error rate, and customer-facing behavior.
8. **Document the root cause** and add or tune alerts to detect the problem earlier.

## Alert Design

Create alerts for conditions such as:

- CPU above 80% for a sustained period.
- Available memory below a safe threshold.
- Disk space or disk latency outside normal limits.
- Increased HTTP 5xx errors.
- Website availability test failures.

Alerts should notify the responsible team through an action group. Thresholds should avoid both missed incidents and excessive false alarms.

## Important Troubleshooting Principle

Do not restart the server or revert configuration blindly before collecting evidence. Restarting may temporarily hide the symptom and destroy useful diagnostic information. Reverting a change without understanding it can create a second outage.

## Verification Plan

1. Confirm metrics show when CPU and response time increased.
2. Query logs for errors during the incident window.
3. Use Activity Log to identify the network change and its actor.
4. Apply the evidence-based fix.
5. Confirm CPU and error rate return to normal.
6. Confirm the website responds successfully from an external test.
7. Confirm alerts fire during a controlled test and reach the correct recipients.

## Concepts Learned

- Metrics show how big a problem is; logs help explain why it happened.
- Activity Log shows administrative changes and who made them.
- Troubleshooting should follow evidence and timelines.
- Alerts provide early warning but require sensible thresholds.
- Verification is part of the fix, not an optional final step.
