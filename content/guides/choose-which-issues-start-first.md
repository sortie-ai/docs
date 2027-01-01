---
title: "How to Choose Which Issues Your Coding Agents Start First"
linkTitle: "Choose Which Issues Start First"
description: "More issues waiting than agents? Make Sortie start urgent or nearly finished work first on Jira, Linear, GitHub, GitLab, or Gitea, and check the order."
author: Sortie AI
date: 2027-01-01
weight: 94
url: /guides/choose-which-issues-start-first/
---
When more issues wait than you have agent slots, the order decides what gets done today. By default Sortie takes the tracker's priority order, then the oldest issue. This guide shows you how to put your own order in front of that, for example incidents first, then work that is one step from done, and chores last.

## Prerequisites

- Sortie connected to your tracker, such as with [Connect to Jira](/guides/connect-to-jira/) or [Connect to GitHub](/guides/connect-to-github/)

## Write the order

Add `candidate_order` under `dispatch` in `WORKFLOW.md`. This Jira workflow runs three agents:

```yaml
---
tracker:
  kind: jira
  endpoint: $SORTIE_JIRA_ENDPOINT
  api_key: $SORTIE_JIRA_API_KEY
  project: PAY
  active_states: [To Do, In Progress, Ready to Deploy]
  terminal_states: [Done]
  handoff_state: In Review

agent:
  kind: claude-code
  max_concurrent_agents: 3

dispatch:
  candidate_order:
    - labels: incident
    - state: Ready to Deploy
    - priority: [Highest, High]
    - rest
    - labels: [chore, tech-debt]
---
Resolve {{ .issue.identifier }}: {{ .issue.title }}
```

Each waiting issue goes to the first entry it meets, reading from the top. `rest` stands for every issue that meets none, so an entry below `rest` means "do these last". Issues that land in the same entry start by tracker priority, then oldest first.

Because the first match wins, a chore marked `High` goes with the `High` issues here. To send every chore to the back, drop the priority entry. Issues in `rest` already start by priority, so urgent work still leads:

```yaml
dispatch:
  candidate_order:
    - labels: incident
    - state: Ready to Deploy
    - rest
    - labels: [chore, tech-debt]
```

## Describe urgency the way your tracker does

A `priority` entry compares the names your tracker uses. Pick the form that matches your tracker.

| Tracker | Write |
| --- | --- |
| Jira | `priority: [Highest, High]`, using your site's priority names |
| Linear | `priority: [Urgent, High]` |
| GitHub | `priority: [Urgent, High]`, using the options of the `Priority` issue field |
| GitLab, Gitea | `labels: priority/high`, or whatever labels you use |
| File | `priority: { lte: 2 }`, with the numbers in your file |

A GitHub repository that keeps priority in labels uses `labels` too.

### GitHub: send low priority behind the empty ones

Without any list, GitHub issues that have a `Priority` value start before issues that don't, and that includes `Low`. For a field with the options `Urgent`, `High`, `Medium`, and `Low`, this list puts `Low` behind the issues nobody has rated:

```yaml
dispatch:
  candidate_order:
    - priority: [Urgent, High, Medium]
    - rest
    - priority: Low
```

## Finish work before starting more

Use `state` to pull forward the issues closest to done, as `Ready to Deploy` does in the example. The state must be in `tracker.active_states`, and on GitHub, GitLab, and Gitea it is the state label.

If a [dispatch rule](/guides/configure-dispatch-rules/) already describes the work, name the rule and don't repeat its conditions:

```yaml
dispatch:
  rules:
    - name: incident
      match:
        labels: ["incident", "sev-*"]
      template: ./prompts/incident.md
  candidate_order:
    - rule: incident
    - state: Ready to Deploy
```

An entry with several conditions needs all of them, and a list inside one condition needs any of them. Every condition is listed in the [candidate order reference](/reference/workflow-config/#candidate-order).

## Check the order

Check the file first:

```bash
sortie validate WORKFLOW.md
```

It fails on a misspelled condition, an unknown rule name, or an entry that no issue can reach. It also warns about a state that isn't active and a priority your tracker can't supply.

Then ask what would start right now. A dry run reads the tracker and starts no agent:

```bash
sortie --dry-run WORKFLOW.md
```

The candidate lines come in start order. For the first workflow above, with six issues waiting:

```
level=INFO msg="dry-run: candidate" issue_id=1 issue_identifier=PAY-118 title="Card payments fail for some banks" state="To Do" would_dispatch=true global_slots_available=3 state_slots_available=3 priority=1 order_entry="[0] labels: incident" priority_name=Highest
level=INFO msg="dry-run: candidate" issue_id=4 issue_identifier=PAY-088 title="Add a refund reason field" state="Ready to Deploy" would_dispatch=true global_slots_available=2 state_slots_available=2 priority=3 order_entry="[1] state: Ready to Deploy" priority_name=Medium
level=INFO msg="dry-run: candidate" issue_id=3 issue_identifier=PAY-097 title="Upgrade the CSV export library" state="To Do" would_dispatch=true global_slots_available=1 state_slots_available=1 priority=2 order_entry="[2] priority: Highest, High" priority_name=High
level=INFO msg="dry-run: candidate" issue_id=2 issue_identifier=PAY-101 title="Round currency totals correctly" state="To Do" would_dispatch=false global_slots_available=0 state_slots_available=0 priority=2 order_entry="[2] priority: Highest, High" priority_name=High
level=INFO msg="dry-run: candidate" issue_id=6 issue_identifier=PAY-110 title="Show the invoice number in receipts" state="To Do" would_dispatch=false global_slots_available=0 state_slots_available=0 priority=4 order_entry="[3] rest" priority_name=Low
level=INFO msg="dry-run: candidate" issue_id=5 issue_identifier=PAY-064 title="Remove the old webhook handler" state="To Do" would_dispatch=false global_slots_available=0 state_slots_available=0 priority=3 order_entry="[4] labels: chore, tech-debt" priority_name=Medium
level=INFO msg="dry-run: complete" candidates_fetched=6 would_dispatch=3 ineligible=3 max_concurrent_agents=3
```

`order_entry` shows which entry took each issue, counting from `0`. `PAY-097` is a chore, and it still starts third because the `High` entry comes before the chore entry.

A running Sortie picks up an edit to the list at its next poll. Each `issue dispatched` log line then carries `order_entry`, and **Not dispatched** on the [dashboard](/reference/dashboard/#overview) lists the waiting issues in start order.

## Troubleshooting

**An issue started that the list puts further down.** The list orders waiting issues only. An issue that has already started keeps its turn: its next session, or a retry that is due, goes ahead of the list, and no running session is stopped. A retry that is still backing off holds no slot, so waiting issues can start meanwhile.

**An issue near the top waits while a lower one starts.** Something holds the higher one, such as an open blocker, or a full [per-state limit](/reference/workflow-config/#agent) for its state. **Not dispatched** gives the reason.

**An entry takes nothing.** Look at `order_entry` for the issue you expected. An earlier entry may have taken it. If not, check that the names match your tracker's, and read the log for `candidate order label missing from tracker labels` or `priority name missing from tracker priorities`.
