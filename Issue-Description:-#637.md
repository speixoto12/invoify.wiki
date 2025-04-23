# Max Safe Integer  ([#637](https://github.com/al1abb/invoify/issues/637))

## Issue Description & Requirements

Issue [#637](https://github.com/al1abb/invoify/issues/637) identified a bug that caused the Invoify application to crash when processing extremely large numeric values during total calculations. This was due to a RangeError thrown by JavaScript when numbers exceeded the Number.MAX_SAFE_INTEGER limit.

The application already included a lower-bound check (ensuring numbers were greater than 0), but it lacked an upper-bound check to prevent values from exceeding JavaScript's numeric safety limits.

This bug disrupted the user experience by causing the app to crash when unusually large invoice totals were entered, resulting in lost progress or forced form resets. The browser console confirmed the issue with RangeError messages referencing unsafe numeric values.

## Changes to the source code

This bug was fixed by changing 1 source file (more details available on the opened [pull request](https://github.com/al1abb/invoify/pull/648/files)):

- lib/schemas.ts -> Added upper-bound check to prevent values from exceeding JavaScript's limit.

![file-changes](https://github.com/user-attachments/assets/b6ce310b-3e8b-4857-9a07-e8914e85f35d)

