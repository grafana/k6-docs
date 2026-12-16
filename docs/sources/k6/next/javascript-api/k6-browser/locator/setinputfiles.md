---
title: 'setInputFiles(files[, options])'
description: 'Set or clear the files selected in a file input using a browser locator.'
---

# setInputFiles(files[, options])

Sets the files selected in an `<input type="file">` element. The locator must match exactly one element. If it matches more than one, the returned promise rejects with a strict mode violation error. If it matches none, the method waits until the timeout.

Each call replaces the current selection. To select multiple files, use an input with the `multiple` attribute. To clear the selection, pass an empty array (`[]`).

| Parameter           | Type               | Default  | Description                                                                                                                                                                      |
| ------------------- | ------------------ | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| files               | object or object[] | Required | A file descriptor or an array of file descriptors.                                                                                                                               |
| file.name           | string             | Required | The file name, such as `report.txt`.                                                                                                                                             |
| file.mimetype       | string             | Required | The MIME type, such as `text/plain`.                                                                                                                                             |
| file.buffer         | string             | Required | The file contents encoded as a Base64 string. Use [encoding.b64encode()](https://grafana.com/docs/k6/<K6_VERSION>/javascript-api/k6-encoding/b64encode/) to encode the contents. |
| options             | object             |          | Optional settings.                                                                                                                                                               |
| options.noWaitAfter | boolean            | `false`  | If `true`, return without waiting for any navigation triggered by the selection.                                                                                                 |
| options.timeout     | number             | `30000`  | Maximum time to wait in milliseconds. Pass `0` to disable the timeout. You can change the default with `setDefaultTimeout()` on the page or browser context.                     |

### Returns

| Type            | Description                                              |
| --------------- | -------------------------------------------------------- |
| `Promise<void>` | A promise that resolves when the file selection changes. |

### Example

This example selects one file, replaces it with two files, and then clears the selection.

```javascript
import { browser } from 'k6/browser';
import encoding from 'k6/encoding';

export const options = {
  scenarios: {
    ui: {
      executor: 'shared-iterations',
      options: { browser: { type: 'chromium' } },
    },
  },
};

export default async function () {
  const page = await browser.newPage();

  try {
    await page.setContent('<input type="file" multiple>');
    const input = page.locator('input[type="file"]');
    const report = {
      name: 'report.txt',
      mimetype: 'text/plain',
      buffer: encoding.b64encode('Monthly report'),
    };
    const notes = {
      name: 'notes.txt',
      mimetype: 'text/plain',
      buffer: encoding.b64encode('Review notes'),
    };

    await input.setInputFiles(report);
    await input.setInputFiles([report, notes], { timeout: 5000 });
    await input.setInputFiles([]);
  } finally {
    await page.close();
  }
}
```
