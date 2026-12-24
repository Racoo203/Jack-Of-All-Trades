---
title: "Cloud Scalability"
domain: "Computer Science & Data Engineering"
course: "Cloud Computing"
course_code: "MA3001B"
course_name: "Final Semester Data Science Modules"
course_unit: "Cloud Computing, Monitoring and optimization"
unit: "Cloud Fundamentals"
level: BSc
status: drafted
confidence: 0
source: mixed
source_ref: "MA3001B Cloud Computing module page (scalability strategies); Microsoft Learn, Azure Monitor autoscale"
tags: [cloud-computing, cloud-fundamentals, scalability]
---
## Definition
**Scalability** is the ability to serve more load by adding resources.

- **Scale up** (vertical): a bigger machine.
- **Scale out** (horizontal): more machines of the same size, with a **load balancer** that shares the requests among them.

**Elasticity** is doing it automatically in both directions, following the load.

## Properties
### Up or out
| | Up | Out |
|---|---|---|
| Changes in the code | none | the service must be stateless |
| Limit | the largest machine sold | much higher |
| If a machine fails | the service stops | the others continue |
| Typical use | databases | web services |

**Stateless** means that no copy keeps anything the next request needs. Sessions, files and counters go to a database, a cache or [[Object Storage]], and then any copy can serve any user.

### An autoscaling rule
<!-- ADDED: canonical, not in source notes -->
Suppose $n$ copies run at average utilisation $u$ and the target is $u^*$. The total work is $nu$, so the number of copies that brings it to the target is
$$
n'=\left\lceil \frac{n\,u}{u^*}\right\rceil .
$$
It assumes that the work divides evenly and that the measured resource is the one that limits. If requests are waiting for a database, adding web servers makes things worse.

### Avoiding oscillation
<!-- ADDED: canonical, not in source notes -->
A single threshold makes the system add and remove copies all the time. Three remedies are used together:
- different thresholds for growing and shrinking, for example above 70% and below 30%. Before removing a copy, check that the rest would not pass the upper threshold: $nu/(n-1)<0.7$;
- a **cool-down** time between changes;
- a minimum and a maximum. The maximum also protects the bill.

New copies take time to start, so the rule must react before saturation. For peaks known in advance, scale on a schedule.

### Availability
<!-- ADDED: canonical, not in source notes -->
If a service needs *all* of its components, and they fail independently, its availability is the product $\prod_i a_i$, lower than any of them. If any *one* of $n$ equal copies is enough, it is $1-(1-a)^n$. Real copies share networks and code, so failures are not independent and this last value is optimistic.

## Examples
**Rule.** Three copies at 85% with a target of 60%: $\lceil 3\cdot0.85/0.6\rceil=\lceil4.25\rceil=5$. Later, four copies at 25%: $\lceil 4\cdot 0.25/0.6\rceil=2$.

**Availability.** A web app (99.95%) that needs its database (99.99%) is available $0.9995\cdot0.9999\approx99.94\%$ of the time, about 26 minutes down in a 730-hour month. Two independent copies of a 99% service reach $1-0.01^2=99.99\%$.

## See also
[[Cloud Computing]], [[Cloud Monitoring]], [[Cloud Cost Management]], [[Azure App Service]], [[Serverless Computing]], [[Queueing System]], [[Little's Law]], [[Denial-of-Service Attack]]
