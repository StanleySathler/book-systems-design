# Chapter 2 — Everything Fails

*Failures aren't exceptions. They're part of running software.*

Imagine you built an email API.

The architecture is simple:

`API → PostgreSQL → SQS → Worker → Email Provider`

Everything works perfectly.

Until one day, your email provider stops responding.

Your workers keep waiting. Jobs pile up. Users complain.

You restart the workers.

Nothing changes.

**Your workers weren't broken. Your assumption was.**

You assumed the email provider would always respond.

## 1. Every component can fail

Your system depends on multiple components.

Each one can fail differently.

| Component | Possible failure |
|---|---|
| API server | Crashes during a request |
| Database | Becomes unavailable |
| Message broker | Stops accepting messages |
| Worker | Crashes while processing a job |
| Network | Drops or delays requests |
| Email provider | Times out or rejects requests |

Some failures are obvious.

If PostgreSQL is down, your API probably returns an error.

Others are harder to detect.

What if PostgreSQL is working, but queries suddenly take 30 seconds?

What if your email provider accepts requests but never delivers emails?

**A component doesn't need to crash to become a problem.**

## 2. A timeout doesn't mean failure

Imagine your worker sends an email.

It calls the provider.

The provider accepts the email, but the response gets lost.

Your worker waits five seconds.

Then it times out.

Did the email get sent?

You don't know.

```mermaid
sequenceDiagram
    participant W as Worker
    participant P as Provider
    W->>P: Send email
    Note right of P: Email accepted
    P--xW: Response lost
    Note over W: Timeout
```

The provider accepted the email, but the worker never received confirmation.

If the worker retries, the user might receive the same email twice.

If it doesn't retry, the email might never be sent.

This is one of the hardest problems in distributed systems.

**A timeout tells you that you didn't receive a response. It doesn't tell you what happened on the other side.**

We'll solve part of this problem with idempotency in Chapter 11.

## 3. Failures spread

Imagine your email provider becomes slow.

Normally, each request takes 100 milliseconds.

Now, each request takes 10 seconds.

Your workers can process far fewer jobs.

The queue grows.

You add more workers to catch up.

But those workers create even more requests to the slow provider.

The provider gets overwhelmed.

Things become worse.

This is called a **cascading failure**.

One slow dependency can eventually affect your entire system.

Notice something important:

Nothing necessarily crashed.

Every component might still be running.

But the system is no longer doing its job.

## 4. Redundancy isn't always enough

Suppose you add a second email provider.

If the first provider fails, you switch to the second.

Problem solved?

Not entirely.

What if both providers depend on the same cloud region?

What if your database is unavailable, so workers can't retrieve emails?

What if your fallback provider has a much lower sending limit?

Adding more components can improve reliability.

But it also introduces complexity and new failure scenarios.

**Redundancy only helps when the backup can survive the failure affecting the primary.**

## 5. Design for recovery, not perfection

You cannot prevent every failure.

But you can decide what happens when one occurs.

For our email API:

| Failure | Possible response |
|---|---|
| Database unavailable | Reject new requests |
| Message broker unavailable | Keep accepted jobs in a durable outbox |
| Worker crashes | Let another worker retry the job |
| Provider times out | Retry safely using idempotency |
| Provider stays down | Pause or slow retries; consider fallback |
| Queue grows too large | Apply backpressure or rate limits |

Each solution comes with trade-offs.

For example, retrying improves the chance of delivery.

But aggressive retries can overwhelm a recovering provider.

That's why reliable systems need more than retries.

They need timeouts, backoff, idempotency, monitoring, and recovery strategies.

We'll explore each one in later chapters.

## 6. The most important lesson

Failures aren't rare events you handle after launching.

They're normal events you should expect during design.

Don't ask:

*"What if this component fails?"*

Ask:

*"When this component fails, what happens to the rest of the system?"*

Then ask:

*"How does the system recover?"*

**Remember:** You can't stop everything from failing. But you can stop one failure from becoming everyone's problem.

---

## Quick challenge

Your email API has 20 workers.

Each worker can process 10 emails per second.

Normally, the provider responds in 100 milliseconds.

Suddenly, the provider starts taking 15 seconds to respond.

Your queue begins growing.

**What would you do?**

Would you add more workers, increase timeouts, retry failed requests, or temporarily stop sending?

Think about what happens to the provider when you increase the number of concurrent requests.

*Next: Chapter 3 — Latency vs. Throughput. Why making individual requests faster doesn't always mean your system can handle more traffic.*
