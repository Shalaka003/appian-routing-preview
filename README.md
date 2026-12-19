# Routing preview · Appian

**Find the approvals worth automating.** Process owners can replay an intake queue before routing real requests. Exceptions keep their original owner and count toward handling time.

[Open the interactive concept](https://shalaka003.github.io/appian-routing-preview/) · [One-page proposal](brief.pdf) · [Product reference](https://appian.com/learn/topics/process-automation/what-is-process-automation)

![Interactive preview of Routing preview](preview.png)

## Try both paths

Start in **Expense approvals · Sandbox**. These examples use simulated records.

| Choose | Expected behavior |
| --- | --- |
| Preview route | The policy check passes. Finance still owns the approval. Projected weekly savings are 600 minutes in the routine queue. |
| Show correction | Return only the missing field to the requester. At high exception volume the model adds 160 minutes of work. |

Open **Explore the model** to inspect the underlying scenarios. You can change inputs and replay the decision without affecting a real account.

## Design rationale

An exception can cost more than the time saved on several requests. I’d define a Jira story that routes only complete records to a named owner. A missing cost center returns to the requester with the exact field highlighted.

## Pilot and rollback

**Primary measure** · Minutes per submitted request

Replay two weeks of intake with Operations. Measure human minutes per submitted request by request type, including rework. Require four hours back per week. Stop if any approval bypasses its owner and restore the original queue.

## Run locally

Download the repository and open `index.html` in a browser. The preview and `sandbox.html` work without dependencies, accounts, API keys or a build step. Open the proposal from the preview to inspect the experiment design. Reload to reset local state.

## Scope

Independent product exploration by [Shalaka Deshpande](https://github.com/Shalaka003). The examples illustrate a hypothesis. They do not report company performance or imply an affiliation with Appian. No production connections, transactions or live writes.
