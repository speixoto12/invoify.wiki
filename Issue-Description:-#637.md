# Max Safe Integer  ([#637](https://github.com/al1abb/invoify/issues/637))

## Issue Description & Requirements

Issue [#637](https://github.com/al1abb/invoify/issues/637) identified a bug that caused the Invoify application to crash when processing extremely large numeric values during total calculations. This was due to a RangeError thrown by JavaScript when numbers exceeded the Number.MAX_SAFE_INTEGER limit.

The application already included a lower-bound check (ensuring numbers were greater than 0), but it lacked an upper-bound check to prevent values from exceeding JavaScript's numeric safety limits.

This bug disrupted the user experience by causing the app to crash when unusually large invoice totals were entered, resulting in lost progress or forced form resets. The browser console confirmed the issue with RangeError messages referencing unsafe numeric values.

## Changes to the source code

This bug was fixed by changing 1 source file (more details available on the opened [pull request](https://github.com/al1abb/invoify/pull/648/files)):

- lib/schemas.ts -> Enhanced ```unitPrice``` input validation by enforcing an upper limit to prevent excessive values

![file-changes](https://github.com/user-attachments/assets/b6ce310b-3e8b-4857-9a07-e8914e85f35d)

## Design of the fix

Upon submission, the validator was already checking whether the value is greater than zero, as negative or zero values are not valid in the context of invoice pricing. If this condition fails, the client receives an error message: ```"Must be a number greater than 0"```.

If the value passes this initial check, the validator now also verifies whether the number is within JavaScript’s safe integer range by ensuring it is less than or equal to ```Number.MAX_SAFE_INTEGER``` (9007199254740991). If the value exceeds this limit, another error is returned to the client: ```"Must be ≤ 9007199254740991"```.

If both conditions are met, the validator returns a success response, indicating that the ```unitPrice``` value is valid and safe to use in calculations.

This validation ensures that user input remains within safe and expected bounds, preventing client-side errors and improving the reliability of the application's financial computations.

Below is a sequence diagram illustrating the validation process for the ```unitPrice``` field.

```mermaid
sequenceDiagram
    participant C as Client
    participant V as Validator
    C->>V: Submit unitPrice value
    V->>V: Check if value > 0
    alt value > 0
        V->>V: Check if value ≤ MAX_SAFE_INTEGER
        alt within range
            V-->>C: Validation Success
        else
            V-->>C: Error: "Must be ≤ 9007199254740991"
        end
    else
        V-->>C: Error: "Must be a number greater than 0"
    end
```