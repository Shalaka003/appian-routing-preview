# Appian — When does automated routing add work?

Work sample for **Product Manager** by [Shalaka Deshpande](https://www.linkedin.com/in/shalaka3/)

A missing cost center sends an expense back for correction. Extra handling can erase the time saved on routine requests.

[Open the demo](https://shalaka003.github.io/appian-routing-preview/)  •  [Read the brief](brief.pdf)  •  [Try the sandbox](https://shalaka003.github.io/appian-routing-preview/sandbox.html)  •  [Product reference](https://appian.com/learn/topics/process-automation/what-is-process-automation)

## Try it

- **Preview route** — The policy check passes. Finance still owns the approval. Projected weekly savings are 600 minutes in the routine queue.
- **Show correction** — Return only the missing field to the requester. At high exception volume the model adds 160 minutes of work.

## Decision rule

Replay two weeks of requests, including rework. Require four hours saved per week. Restore the original queue if any approval bypasses its owner.

---

Independent proposal with simulated examples. To run locally, open `index.html` in a browser.
