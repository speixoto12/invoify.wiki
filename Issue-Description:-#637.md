# Print Invoice Immediately ([#637](https://github.com/al1abb/invoify/issues/637))

## Issue Description & Requirements

Issue [#637](https://github.com/al1abb/invoify/issues/637) identified a bug that caused the Invoify application to crash when processing extremely large or small numeric values during total calculations. This was due to a RangeError thrown by JavaScript when numbers exceeded the safe range supported by the engine.

The issue created a significant disruption in the user experience, particularly for those entering large invoice totals or dealing with edge-case number values. A crash at this stage prevented users from completing their tasks, causing data loss or forcing a manual reset of the form.

In the browser console, the error message clearly indicated that the application failed to handle numbers beyond JavaScript's Number.MAX_SAFE_INTEGER or below Number.MIN_SAFE_INTEGER.
