# Custom inputs is not visible ([#415](https://github.com/al1abb/invoify/issues/415))

## Issue Description & Requirements
The issue presented above describes a bug that does not allow the full presentation of the data that is supposed to be in the program output.

In the first section of the platform (1. From & To), the user has the chance of adding as many new fields as he wants, being able to custom them later. However, the content of those fields was not being passed to the final pdf (as the base fields were), which shows a lack of consistency when handling the data from its very beginning to the final destination (pdf).

The presentation of the new fields in the final pdf would ensure consistency when it comes to data handling as well as it would allow the user to see all the information passed in the form.

## Changes in the source code
The bug was fixed by changing two 2 files:
* [app/components/templates/invoice-pdf/InvoiceTemplate1.tsx](https://github.com/al1abb/invoify/pull/673/files#diff-716af5261311fad99041ced978a2ec507ae5c8b7cc6ec537ea10e2785e69be5f)
<img width="712" alt="Screenshot 2025-04-23 at 16 35 36" src="https://github.com/user-attachments/assets/7327e9bf-5069-438a-a34a-ee63382f1cb8" />

* [app/components/templates/invoice-pdf/InvoiceTemplate2.tsx](https://github.com/al1abb/invoify/pull/673/files#diff-e7689a005d63884cc7f6f2e72cb73ea7b0f44d60b67ff08c447fab5159f011c9)
<img width="673" alt="Screenshot 2025-04-23 at 16 36 24" src="https://github.com/user-attachments/assets/42cd6a8c-0137-48eb-864e-e9104312e787" />

## Design of the fix
The data passed by props to the component where the data was being presented included the objects _sender_, _receiver_ and _details_. However, the customInputs field of both sender and receiver objects was not being displayed. Thus, it was only needed to choose a place within the pdf to display them.


