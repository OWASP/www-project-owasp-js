---
layout: col-sidebar
title: OWASP-js
tags: owasp, logging, nodejs, javascript, typescript, security
level: 2
type: code
pitch: Standardized, type-safe OWASP security logging vocabulary and security utilities for Node.js and TypeScript.
---

[![npm version](https://img.shields.io/npm/v/owasp.svg)](https://www.npmjs.com/package/owasp)
[![GitHub release](https://img.shields.io/github/v/release/quinnturner/owasp-js.svg)](https://github.com/quinnturner/owasp-js/releases)
[![License](https://img.shields.io/github/license/quinnturner/owasp-js.svg)](https://github.com/quinnturner/owasp-js/blob/main/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/quinnturner/owasp-js.svg?style=social)](https://github.com/quinnturner/owasp-js/stargazers)

OWASP-js brings [OWASP's Application Logging Vocabulary](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Vocabulary_Cheat_Sheet.html) to the JavaScript ecosystem as a type-safe package. It also provides small DOM helpers that apply OWASP guidance by default.

## Why

Logging is often inconsistent across teams: every developer picks their own event names, levels and fields, which makes monitoring and alerting unreliable. OWASP's logging vocabulary solves the naming problem; OWASP-js makes it practical to use in TypeScript without looking up the cheat sheet or risking typos.

## What you get

- **`owasp/vocab`** — the OWASP logging vocabulary as typed functions, covering authentication, authorization, session management, input validation, malicious behavior, privilege changes, file uploads and MCP events.
- **`owasp/dom`** — DOM helpers such as `openPopup`, which applies `noopener` and `noreferrer` correctly.

## Getting started

```bash
npm install owasp
```

```ts
import { authn_login_fail, authn_login_success } from "owasp/vocab";
import { openPopup } from "owasp/dom";

logger.warn({ event: authn_login_fail(userId) }, "Login failed");
logger.info({ event: authn_login_success(userId) }, "Login succeeded");

openPopup("https://example.com", "example");
```

The package works with any logger. See the [README](https://github.com/quinnturner/owasp-js#readme) for a full Express and Pino example.

## Monitoring

Logging events is only useful when they drive alerts. The [monitoring guide](https://github.com/quinnturner/owasp-js/blob/main/docs/vocab-monitoring.md) contains example queries and alerts for Datadog and Kibana.

## Roadmap

- ✅ Implement the full OWASP logging vocabulary
- ✅ Add DOM security utilities

## Get involved

OWASP-js is an OWASP Incubator project. Contributions are welcome: open an issue or pull request in the [implementation repository](https://github.com/quinnturner/owasp-js), or read the [contributing guide](https://github.com/OWASP/www-project-owasp-js/blob/main/CONTRIBUTING.md). Everyone involved is expected to follow the [OWASP Code of Conduct](https://owasp.org/www-policy/operational/code-of-conduct).

## Project background

OWASP-js started in 2024 after a colleague introduced the OWASP Logging Cheat Sheet. Applying the vocabulary by hand across Node.js services was error-prone, and no package existed to make the event names type-safe. The project was published as [`owasp`](https://www.npmjs.com/package/owasp) on npm and adopted by OWASP shortly afterwards.
