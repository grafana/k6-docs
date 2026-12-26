---
title: "When to use sleep() and page.waitForTimeout()"
description: "Choose a non-blocking pause for user think time or wait for a specific browser event."
weight: 700
---

# When to use sleep() and page.waitForTimeout()

## When to use `sleep()`

In a synchronous protocol-level test, you can use [`sleep()`](https://grafana.com/docs/k6/<K6_VERSION>/javascript-api/k6/sleep/) to pause a VU between requests.

Avoid `sleep()` in browser tests. It blocks the VU's JavaScript event loop, so the VU can't process pending callbacks or resume asynchronous code during the pause.

## When to use `page.waitForTimeout()`

To model the time a user spends reading a page, use [`await page.waitForTimeout(1000)`](https://grafana.com/docs/k6/<K6_VERSION>/javascript-api/k6-browser/page/waitfortimeout/) for a one-second pause. The VU can process other asynchronous work while it waits.

If your next action depends on a change in the page, wait for that change directly. For example, use `await page.locator('#receipt').waitFor({ state: 'visible' })` to wait for a receipt to appear. A timeout alone tells you nothing about whether the receipt is visible.

See [Simulate user input delay](https://grafana.com/docs/k6/<K6_VERSION>/using-k6-browser/recommended-practices/simulate-user-input-delay/) for more examples.
