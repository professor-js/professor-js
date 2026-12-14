```
HAMZA SULYMAN / cloud engineer
systems thinking | reproducibility | operational restraint

+----------+        +---------------+        +--------------+
| internet | -443-> | fw + TLS      | -8080> | app          |
| clients  |        | no open SSH   |        | php / python |
+----------+        +---------------+        +------+-------+
 untrusted           boundary                       |
                                                    | 3306, private only
                                                    v
                                             +--------------+
                                             | state        |
                                             | db + backups |
                                             | restore-test |
                                             +--------------+

state lives in one place. backups are restored, not assumed.
```

```
HAMZA SULYMAN
cloud engineer

systems thinking / reproducibility / operational restraint
```

---

```
## ABOUT

I design, provision, and operate small, boring, reliable systems.
Infrastructure, networking, automation, security, reliability, cost.
PHP/WordPress and Python are workloads I run, not the headline.
```

```
## PRINCIPLES

systems thinking
  Boundaries, data flow, state placement, and failure
  come before code.

reproducibility
  Anything I build can be provisioned, run, verified,
  and torn down from the repo alone.

operational restraint
  Simplest setup that meets the need. Every added component
  needs a concrete operational reason, not hypothetical scale.
```

```
## HOW I WORK

[1] IaC first          networking, compute, storage, IAM as code;
                       no console clicking
[2] diagrams + ADRs    text diagrams of trust boundaries, traffic,
                       state; ADR per decision
[3] observability      health checks, logs, metrics, alerts,
                       failure table
[4] cost discipline    baseline monthly estimate, right-sizing,
                       verified teardown
[5] deterministic      pinned versions, no secrets in Git,
                       fail-fast config, tests, clean history

rules
  - default to the simple option
  - least privilege; no 0.0.0.0/0 on SSH or database ports
  - a backup that has not been restored is an assumption
```

```
## SELECTED WORK

backup-verify          scheduled backup + restore-verification CLI
                       [repo link]

webhook-queue          webhook ingress, durable queue, bounded worker
                       [repo link]

wordpress-hardened     hardened single-host WordPress
                       [repo link]
```

```
## STACK

infra        [Terraform / cloud provider]
runtime      Linux, Python, PHP
ops          [logging / monitoring tooling]
workloads    WordPress, webhook workers, CLIs
```

```
## ADR FORMAT

Status
Context
Decision
Trade-offs: Gained / Gave up

Readable in 60 seconds or it gets cut.
```

```
## CONTACT

[email]
[linkedin]
```