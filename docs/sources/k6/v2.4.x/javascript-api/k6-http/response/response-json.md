---
title: 'Response.json( [selector] )'
description: 'Parses the response body as JSON or extracts a value with a selector.'
---

# Response.json( [selector] )

Call `res.json()` to parse the entire response body. k6 caches the parsed result for subsequent calls without a selector.

To extract a specific value, pass a [GJSON selector](https://github.com/tidwall/gjson#path-syntax) as a string, for example `res.json('user.name')`. Calls with a selector query the response body directly.

| Param    | Type   | Description                      |
| -------- | ------ | -------------------------------- |
| selector | string | Optional path to the JSON value. |

### Returns

For a valid JSON body, the result is the entire JSON value or the value matched by the selector. It can be an object, an array, a string, a number, a boolean, or `null`.

If the selector doesn't match, the result is `undefined`. Compare with `=== undefined` to distinguish a missing field from a field whose value is `null`, `false`, `0`, or an empty string.

For example, given the body `{"user":{"name":null,"active":false}}`:

| Expression                | Result      |
| ------------------------- | ----------- |
| `res.json('user.email')`  | `undefined` |
| `res.json('user.name')`   | `null`      |
| `res.json('user.active')` | `false`     |

### Example

```javascript
import http from 'k6/http';

export default function () {
  const res = http.get('https://quickpizza.grafana.com/api/json?foo=bar');

  console.log(res.json());
}
```
