# Chapter 3 — Latency vs. Throughput

*Fast requests don't always mean a fast system.*

Imagine you built an API that sends emails.

Each request takes only 50 milliseconds.

That's fast.

Your API works perfectly with 100 users.

Then, one day, 10,000 users start sending emails simultaneously.

Requests become slower. Some time out. Others fail.

But nothing changed in your code.

**Your API was fast. It just couldn't handle the traffic.**

To understand why, we need two concepts: latency and throughput.

## 1. Latency — How long does it take?

Latency measures how long a single operation takes to complete.

For an API, that's usually the time between receiving a request and returning a response.

Suppose your API does three things:

| Operation | Time |
|---|---:|
| Validate request | 5 ms |
| Save to PostgreSQL | 30 ms |
| Build response | 15 ms |
| **Total** | **50 ms** |

Your API's latency is 50 milliseconds.

But this tells us nothing about how many requests your system can handle simultaneously.

That's where throughput comes in.

## 2. Throughput — How much work can it do?

Throughput measures how many operations a system completes per unit of time.

For APIs, we often measure it in **requests per second (RPS)**.

Imagine one worker processes one request at a time.

Each request takes 50 milliseconds.

The worker can theoretically process:

$$
1000 \div 50 = 20 \text{ requests/second}
$$

Now imagine you have 10 workers.

If they work independently, you might handle 200 requests per second.

| Workers | Theoretical capacity |
|---:|---:|
| 1 | 20 RPS |
| 10 | 200 RPS |
| 50 | 1,000 RPS |

*Assuming each worker handles one request at a time, with no shared bottlenecks.*

Real systems are more complicated.

Workers can process requests concurrently. They may spend time waiting for databases or networks.

And adding workers doesn't always increase throughput.

We'll explore why in Chapter 4.

## 3. What happens when traffic exceeds capacity?

Suppose your API can process 200 requests per second.

But suddenly, 500 requests arrive every second.

```mermaid
xychart-beta
    title "Incoming traffic vs. processing capacity"
    x-axis ["0m", "1m", "2m", "3m", "4m", "5m"]
    y-axis "Requests per second" 0 --> 600
    line [100, 150, 500, 500, 500, 500]
    line [200, 200, 200, 200, 200, 200]
```

*First line: incoming requests. Second line: processing capacity.*

Your system receives 300 more requests every second than it can complete.

Those requests must wait somewhere, or be rejected.

If requests wait in a queue, the backlog grows.

After 10 seconds:

**3,000 requests are waiting.**

After 60 seconds:

**18,000 requests are waiting.**

Even though each request takes only 50 milliseconds to process, a newly arriving request might wait much longer before getting its turn.

This is called **queueing delay**.

And it's why latency often increases dramatically when a system approaches its capacity.

## 4. More concurrency isn't always better

Suppose your API becomes slow.

You increase the number of workers from 10 to 100.

Throughput improves.

Great!

But then PostgreSQL starts struggling.

It now receives hundreds of concurrent queries.

CPU usage increases. Connections pile up. Queries become slower.

Your API's latency increases again.

You added more workers, but the database couldn't keep up.

**Concurrency increases the amount of work happening simultaneously. It doesn't guarantee more work gets completed.**

Sometimes, limiting concurrency actually makes a system faster and more stable.

## 5. Little's Law — A useful mental model

There's a simple relationship between three things:

- **L:** Average number of requests in the system.
- **λ:** Average throughput (requests per second).
- **W:** Average time each request spends in the system.

The formula is:

$$
L = \lambda \times W
$$

Imagine your API completes 100 requests per second.

Each request spends an average of 200 milliseconds in the system.

$$
L = 100 \times 0.2 = 20
$$

On average, 20 requests are in progress or waiting.

Now suppose the average time increases to 2 seconds, while throughput stays at 100 RPS.

$$
L = 100 \times 2 = 200
$$

You now have 200 requests in the system on average.

That's ten times more concurrent work.

More connections. More memory. More resources.

Little's Law applies to stable systems over time. If requests keep arriving faster than they complete, the backlog grows instead of settling at a steady average.

**A latency increase can create a resource problem, even without an increase in traffic.**

## 6. The most important lesson

Latency and throughput measure different things.

**Latency:** How quickly one operation completes.

**Throughput:** How many operations your system completes over time.

You need to understand both.

Optimizing latency doesn't necessarily improve throughput.

Increasing throughput can sometimes make latency worse.

And adding workers won't help if a shared dependency is already saturated.

**Remember:** A system isn't scalable just because individual requests are fast. It's scalable when it can handle growing traffic without unacceptable latency or failures.

---

## Quick challenge

Your API handles 1,000 RPS with a p99 latency of 100 milliseconds.

Traffic increases to 2,000 RPS.

You double the number of API servers.

But throughput barely improves, and p99 latency jumps to 3 seconds.

CPU usage on the API servers is only 20%.

PostgreSQL CPU usage is 95%.

**What's happening?**

Would adding more API servers help?

What would you investigate before making changes?

*Next: Chapter 4 — The Bottleneck Problem. Why your system is only as fast as its slowest component.*
