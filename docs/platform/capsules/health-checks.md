---
slug: "/platform/capsules/health-checks"
title: "Health checks"
description: "Use a health check so Code Capsules only sends traffic to replicas that can serve it, and restarts replicas that stop responding."
sidebar_label: "Health checks"
doc_type: explanation
relates_to:
  # Probe behaviour is platform-side and is not in this repo.
  - repo: BrentonJScott/codecaps-site
    paths:
      - src/app/features-legacy/dashboard/capsules/components/capsule-config/**
      - src/app/features-legacy/dashboard/capsules/components/wordpress-config/**
      - src/app/features/dashboard/capsules/pages/dash-capsule-settings-deployment/**
      - src/app/data/capsule/models/rollout-config.ts
---

import DocCardList from '@theme/DocCardList';

# Health checks

Use a health check so Code Capsules only sends traffic to replicas that can serve it, and restarts replicas that stop responding.

## Overview

A health check lets Code Capsules ask your application whether it is ready to serve requests. Code Capsules only sends traffic to replicas that pass the check, and restarts replicas that keep failing it.

## Why it matters

Without a health check, Code Capsules only knows whether your application's process is running, not whether it can serve requests. A running process is not always a working application:

- It can still be starting, for example while it connects to a database or loads its configuration.
- It can be stuck, for example because of a deadlock or because it has run out of connections, and stop responding without exiting.
- It can be running a new version that starts but cannot handle requests.

In each case, your users get errors or timeouts, and nothing fixes the replica until you notice and restart it yourself.

A health check fixes this:

- **No errors during deployments.** New replicas only get traffic after they pass the check. With the default **Rolling update** strategy, old replicas keep serving until then.
- **Bad releases do not go live.** With **Rolling update**, if a new version never passes the check, the old version keeps serving traffic.
- **Automatic recovery.** A replica that stops responding is restarted without you doing anything.
- **High availability.** Your application stays available when part of it fails.

### Health checks and high availability

High availability needs two things:

1. **More than one replica.** If one replica fails, another can serve its traffic. To add replicas, see [Scale your Capsule](/docs/products/backend-capsule/scale/).
2. **A health check.** Code Capsules needs to know which replicas are working. Without one, traffic still goes to a replica that has stopped responding, so some users get errors even though other replicas are fine.

With both, when one replica fails its checks, Code Capsules stops sending it traffic, the other replicas serve your users, and the failing replica is restarted. A single replica with a health check still recovers and deploys without errors, but while it is failing or restarting, nothing else can serve users. For high availability, use a health check with at least two replicas.

A health check is recommended for every Capsule that serves HTTP traffic. **Automatic** with a simple `/health` endpoint is enough for most applications.

## How it works

### Settings

Health checks are available for Backend, Docker, Agent, and WordPress Capsules. Each Configure page shows where to set the health check for its Capsule type.

| Setting       | What Code Capsules checks                                                                                |
| ------------- | -------------------------------------------------------------------------------------------------------- |
| **Off**       | No health check. Traffic is sent to a replica as soon as it starts.                                      |
| **Automatic** | Your endpoint, with recommended timings: the first check runs 10 seconds after start, with a 5 second timeout. |
| **Manual**    | Your endpoint, with your own timeout and time to first check.                                            |

Changing the health check redeploys the Capsule. It does not trigger a new build.

The **Endpoint** is the path in your application that Code Capsules sends an HTTP `GET` request to, for example `/health`. It must start with `/` and cannot contain spaces. The request goes to your Capsule's network port. A WordPress Capsule is checked on port `80`. A response with a status code from `200` to `399` passes the check. Any other status code, or no response before the timeout, fails it.

The **Timeout (seconds)** is how long Code Capsules waits for a response before the check fails. Enter a value from `1` to `60`. **Automatic** uses 5 seconds.

The **Time to first check (seconds)** is how long Code Capsules waits after your application starts before running the first check. Enter a value from `0` to `600`. Give your application enough time to start listening on its port. **Automatic** waits 10 seconds.

### Startup and running

Code Capsules sends the check to each replica on its own, so one unhealthy replica does not affect the others. Each replica goes through two phases.

**Startup.** When a replica starts, Code Capsules waits for the **Time to first check**, then checks the replica until it passes once. While the replica is starting, it gets no traffic. The first check that passes ends startup, and the replica starts getting traffic. If the replica does not pass within 10 minutes of the first check, it is restarted, and startup begins again.

**Running.** After startup, Code Capsules keeps checking the replica and uses the results in two ways:

| Checks failed in a row      | What happens                                                                             |
| --------------------------- | ---------------------------------------------------------------------------------------- |
| 5                           | The replica stops getting traffic. It gets traffic again as soon as it passes a check.  |
| Enough to cover 5 minutes   | The replica is restarted, and goes through startup again.                               |

Two limits stop a short problem from causing a restart. For example, if your endpoint fails while your database restarts, Code Capsules stops sending traffic to the replica after about 50 seconds. When the database is back and the check passes, the replica gets traffic again without a restart. If every replica is failing, requests to the Capsule fail until a replica passes again.

**Check interval.** Code Capsules checks each replica every 10 seconds. If the timeout is longer than 10 seconds, the check runs once per timeout instead, so checks never overlap. The time limits stay about the same, but fewer checks fit in them:

| Timeout     | Check interval | Traffic stops after | Restart after         |
| ----------- | -------------- | ------------------- | --------------------- |
| 1–10 s      | 10 s           | 5 checks, ~50 s     | 30 checks, 5 minutes  |
| 15 s        | 15 s           | 5 checks, ~75 s     | 20 checks, 5 minutes  |
| 30 s        | 30 s           | 5 checks, ~150 s    | 10 checks, 5 minutes  |
| 60 s        | 60 s           | 5 checks, ~5 min    | 5 checks, 5 minutes   |

**Example timeline.** A Capsule uses **Automatic** with the endpoint `/health`, and its application takes 25 seconds to start.

| Time     | Event                                                                                    |
| -------- | ---------------------------------------------------------------------------------------- |
| 0 s      | The replica starts.                                                                      |
| 10 s     | First check. The application is not listening yet, so the check fails.                  |
| 20 s     | The check fails again.                                                                   |
| 30 s     | The check passes. Startup ends, and the replica starts getting traffic.                 |
| Later    | The application's database goes down, and `/health` starts returning `503`.             |
| +50 s    | 5 checks have failed. The replica stops getting traffic.                                 |
| +2 min   | The database is back. The next check passes, and the replica gets traffic again.         |

If the database had stayed down for 5 minutes, the replica would have been restarted.

**Deployments.** How deployments use the health check depends on the deployment strategy:

| Strategy                     | What happens during a deployment                                                                                                                         |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Rolling update** (default) | Old replicas keep serving traffic until the new replicas pass their checks. A version that never becomes healthy does not take your Capsule offline.   |
| **Recreate**                 | Old replicas are stopped before the new ones start. Your Capsule gets no traffic until the new replicas pass their checks, and stays offline if they never do. |

**When the health check is off.** A Backend, Docker, or Agent Capsule gets traffic as soon as its container starts, and is restarted only if its process exits. An application that is still starting, or that has stopped responding without exiting, keeps getting traffic. A WordPress Capsule with the health check off still checks that port `80` accepts connections.

## When to use it

Use **Automatic** for most applications: an Express or Flask app that starts in a few seconds with a `/health` route that responds immediately. Its startup phase allows 10 minutes, so it also works for applications that take a minute or two to start.

| Situation | Setting | Example |
| --- | --- | --- |
| Typical web app that starts in seconds | **Automatic** | Endpoint `/health` |
| Application that takes about 12 minutes to start, such as one that loads a large machine learning model | **Manual** | Timeout `5`, time to first check `300`. The first check runs 5 minutes after start, and the replica then has another 10 minutes to pass it. |
| Endpoint that checks a dependency and sometimes takes up to 8 seconds | **Manual** | Timeout `15`, time to first check `10`. A 15 second timeout makes checks run every 15 seconds, so traffic stops after about 75 seconds of failures. Where you can, make the endpoint faster instead. |

With **Automatic**, the 5-second timeout fails a slow endpoint, and the 10-minute startup limit restarts an application that takes longer to start than that.

### Write a good health check endpoint

- **Respond quickly.** Return a response well within the timeout. A slow endpoint fails checks even when your application is working.
- **Keep it public.** Code Capsules sends the check directly to each replica, so HTTP Basic authentication on your domains does not apply. Authentication in your own application does, so leave the endpoint unauthenticated.
- **Accept any host name.** The check goes to the replica's internal address, not your domain. Frameworks that only accept known host names, such as Django with `ALLOWED_HOSTS`, can reject it with a `400`.
- **Check only what your application needs to serve requests.** If the endpoint also fails when a database is unreachable, every replica stops getting traffic until the database is back. Do this only if your application cannot serve anything without the database.

The check includes an `X-Forwarded-Proto: https` header, the same as traffic from your domains, so applications that redirect HTTP to HTTPS respond as they normally would.

For a WordPress Capsule, `/wp-login.php` is a good endpoint: it loads WordPress and connects to the database without rendering your theme. If a security plugin hides the login page, choose another page that loads WordPress, because a `404` fails the check.

### Example endpoints

Each example returns `200` on `/health`. Make sure the application listens on your Capsule's network port.

```js
// Node.js (Express)
app.get('/health', (req, res) => {
  res.status(200).send('ok');
});
```

```python
# Python (Flask)
@app.get("/health")
def health():
    return "ok", 200
```

```python
# Python (FastAPI)
@app.get("/health")
def health():
    return {"status": "ok"}
```

Django checks the `Host` header against `ALLOWED_HOSTS`, and the check uses the replica's internal address, so a normal view returns `400`. Answer the check in a middleware that runs before Django reads the host:

```python
# myproject/health.py
from django.http import HttpResponse

class HealthCheckMiddleware:
    def __init__(self, get_response):
        self.get_response = get_response

    def __call__(self, request):
        if request.path == "/health":
            return HttpResponse("ok")
        return self.get_response(request)
```

Add it as the first entry in `MIDDLEWARE`:

```python
MIDDLEWARE = [
    "myproject.health.HealthCheckMiddleware",
    # ...
]
```

```go
// Go
http.HandleFunc("/health", func(w http.ResponseWriter, r *http.Request) {
    w.WriteHeader(http.StatusOK)
    w.Write([]byte("ok"))
})
```

To stop traffic to a replica when the database is unreachable, check the database in the endpoint and return `503` when it fails. Keep the check fast, for example a single `SELECT 1`. Only do this if your application cannot serve anything without the database.

```js
app.get('/health', async (req, res) => {
  try {
    await db.query('SELECT 1');
    res.status(200).send('ok');
  } catch {
    res.status(503).send('database unavailable');
  }
});
```

## Related

<DocCardList
  items={[
    {type: 'link', href: '/docs/products/backend-capsule/configure/', label: '🛠️ Configure your Capsule', description: 'Set the health check on a Backend Capsule.'},
    {type: 'link', href: '/docs/products/backend-capsule/scale/', label: '🛠️ Scale your Capsule', description: 'Add replicas for high availability.'},
    {type: 'link', href: '/docs/platform/capsules/what-is-a-capsule/', label: '💡 What is a Capsule', description: 'How Capsules build and deploy.'},
  ]}
/>
