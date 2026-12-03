---
description: A sticky host stays assigned to its selected node during cluster rebalancing.
---

# Sticky host

A sticky host is a host that stays assigned to a specific logical node in a backend cluster. Set `sticky_monitored_by` to `true` when the host must not be moved by the cluster balancer.

Sticky hosts are useful when a host must always be monitored by a particular node because of network access, locality, or another operational requirement.

## How it works

The host assignment is stored in `monitored_by`, which contains the node UUID. The `sticky_monitored_by` flag controls whether the cluster balancer may change that assignment.

| `sticky_monitored_by` | Balancer behavior |
|---|---|
| `false` | The host can be distributed, rebalanced, or moved during failover. |
| `true` | The host is excluded from automatic balancing and remains assigned to its node UUID. |

When an active node fails in an active-standby deployment, the standby takes over the same logical `node_id`. The host does not change its `monitored_by` value; monitoring continues through the standby process after it becomes active.

If the host's node has no standby that can take over the same `node_id`, a sticky host remains assigned to that node and waits for it to return. It is not automatically moved to another node.

## Assign a sticky host

With the backend, set both the node assignment and the sticky flag through the Hosts API:

```http
POST /api/v1/hosts
```

```json
{
  "name": "router-office",
  "adm_status": 1,
  "labels": {},
  "monitored_by": "019bcb00-2fee-70a2-b151-3b1c2de7d947",
  "sticky_monitored_by": true
}
```

To make an existing host sticky, send the same fields to:

```http
PUT /api/v1/hosts/{host_id}
```

The `monitored_by` field can be omitted on an update to keep the current assignment. The node must be active when a new node UUID is assigned.

## Remove the sticky assignment

To remove the host assignment, set `monitored_by` to `null`:

```json
{
  "name": "router-office",
  "adm_status": 1,
  "labels": {},
  "monitored_by": null
}
```

Removing the assignment also resets `sticky_monitored_by` to `false`. An unassigned host can be assigned again automatically by the cluster balancer on a later cycle.

## When to use it

Use a sticky host when:

- the host is reachable only from one node or site;
- the host must stay on a node for locality or licensing reasons; or
- an active-standby pair should continue monitoring the host through the same logical node identity.

Do not use it when the host should move automatically to another node after its owner fails.
