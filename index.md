---
layout: col-sidebar
title: OWASP-js
tags: owasp, logging, nodejs, javascript, typescript, security
level: 2
type: code
pitch: Follow OWASP's application security best practices for Node.js applications.
---

> **Legacy source:** The live OWASP-js project page is maintained in OWASP Nest at
> <https://owasp.org/projects/owasp-js>. This Jekyll source is retained for historical reference.

[![npm version](https://img.shields.io/npm/v/owasp.svg)](https://www.npmjs.com/package/owasp)
[![GitHub release](https://img.shields.io/github/v/release/quinnturner/owasp-js.svg)](https://github.com/quinnturner/owasp-js/releases)
[![License](https://img.shields.io/github/license/quinnturner/owasp-js.svg)](https://github.com/quinnturner/owasp-js/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/quinnturner/owasp-js.svg?style=social)](https://github.com/quinnturner/owasp-js/stargazers)

OWASP-js brings [OWASP's Application Logging Vocabulary](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Vocabulary_Cheat_Sheet.html) to the JavaScript ecosystem as a type-safe package, with the cheat sheet's levels and logger integration built in.

## Why

Logging is often inconsistent across teams: every developer picks their own event names, levels and fields, which makes monitoring and alerting unreliable. OWASP's logging vocabulary solves the naming problem; OWASP-js makes it practical to use in TypeScript without looking up the cheat sheet or risking typos.

It also fixes the part the vocabulary alone cannot: values are encoded so a user ID containing a comma or newline cannot break the event format or forge a log line.

## What you get

- **`owasp/vocab`** — 57 typed events covering authentication, authorization, session management, input validation, malicious behavior, privilege changes, file uploads, MCP events and system events.
- **Levels in code** — `EVENT_LEVELS` and `levelOf` expose the cheat sheet's `INFO` / `WARN` / `CRITICAL` level for every event.
- **Logger adapter** — `createSecurityLogger` picks the right method for pino, bunyan, winston, log4js, or any logger via a small writer callback.
- **Injection-safe values** — commas, percent signs, newlines and control characters are percent-encoded before they enter the event string.

## Getting started

```bash
npm install owasp
```

```ts
import pino from "pino";
import { authn_login_fail, authn_login_success, createSecurityLogger } from "owasp/vocab";

const security = createSecurityLogger(pino());

security.emit(authn_login_fail(userId), { requestId }, "Login failed");
security.emit(authn_login_success(userId), { requestId }, "Login succeeded");
```

The package works with any logger. See the [README](https://github.com/quinnturner/owasp-js#readme) for a full Express and pino example.

## Monitoring

Logging events is only useful when they drive alerts. The [monitoring guide](https://github.com/quinnturner/owasp-js/blob/main/docs/vocab-monitoring.md) contains validated queries and alert guidance for Datadog, Elastic, Splunk, Sentry Logs, New Relic, OpenTelemetry, Grafana Loki, and Sigma.

## Roadmap

- ✅ Implement the full OWASP logging vocabulary
- ✅ Add levels, injection-safe values and a logger adapter
- 🚧 Keep the vocabulary current with the OWASP cheat sheet

## Get involved

OWASP-js is an OWASP Incubator project. Contributions are welcome: open an issue or pull request in the [implementation repository](https://github.com/quinnturner/owasp-js), or read the [contributing guide](https://github.com/OWASP/www-project-owasp-js/blob/main/CONTRIBUTING.md). Everyone involved is expected to follow the [OWASP Code of Conduct](https://owasp.org/www-policy/operational/code-of-conduct).

## Project background

OWASP-js started in 2024 after a colleague introduced the OWASP Logging Cheat Sheet. Applying the vocabulary by hand across Node.js services was error-prone, and no package existed to make the event names type-safe. The project was published as [`owasp`](https://www.npmjs.com/package/owasp) on npm and adopted by OWASP shortly afterwards.
