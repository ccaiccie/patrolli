---
description: A sticky host stays assigned to its selected node during cluster rebalancing.
---

# Sticky host

A sticky host is a host that stays assigned to a specific logical node in a backend cluster. Use the `monitoring` payload to choose automatic assignment or pin the host to a node.

Sticky hosts are useful when a host must always be monitored by a particular node because of network access, locality, or another operational requirement.

## How it works

The host assignment is stored in `monitored_by`, which contains the node UUID. The `sticky_monitored_by` flag controls whether the cluster balancer may change that assignment. The API exposes both fields in responses, but accepts them through the `monitoring` field in create and update requests.

| `monitoring` | Balancer behavior |
|---|---|
| `auto` | The host is left for automatic assignment and may be moved by the cluster balancer. |
| `sticky` with `node_uuid` | The host is assigned to the active node and excluded from automatic balancing. |

When an active node fails in an active-standby deployment, the standby takes over the same logical `node_id`. The host does not change its `monitored_by` value; monitoring continues through the standby process after it becomes active.

If the host's node has no standby that can take over the same `node_id`, a sticky host remains assigned to that node and waits for it to return. It is not automatically moved to another node.

## Assign a sticky host

With the backend, set `monitoring` to the `sticky` variant through the Hosts API. The node must be active:

```http
POST /api/v1/hosts
```

```json
{
  "name": "router-office",
  "adm_status": 1,
  "labels": {},
  "monitoring": {
    "sticky": {
      "node_uuid": "019bcb00-2fee-70a2-b151-3b1c2de7d947"
    }
  }
}
```

To make an existing host sticky, send the same fields to:

```http
PUT /api/v1/hosts/{host_id}
```

For an update, omit `monitoring` to keep the current assignment. The node must be active when a new node UUID is assigned.

## Remove the sticky assignment

To remove the host assignment, set `monitoring` to `null` or use the `auto` variant:

```json
{
  "name": "router-office",
  "adm_status": 1,
  "labels": {},
  "monitoring": null
}
```

Removing the assignment also resets `sticky_monitored_by` to `false`. An unassigned host can be assigned again automatically by the cluster balancer on a later cycle. The `auto` payload is:

```json
{
  "name": "router-office",
  "adm_status": 1,
  "labels": {},
  "monitoring": "auto"
}
```

## When to use it

Use a sticky host when:

- the host is reachable only from one node or site;
- the host must stay on a node for locality or licensing reasons; or
- an active-standby pair should continue monitoring the host through the same logical node identity.

Do not use it when the host should move automatically to another node after its owner fails.
