# About HAProxy

**HAProxy** is a high-performance TCP/HTTP load balancer.

In this project, we use HAProxy in **TCP mode** to:
- Load balance MongoDB read traffic
- Distribute load across multiple secondaries
- Improve read performance & availability

It doesn't interpret MongoDB protocol — it just forwards TCP traffic.

