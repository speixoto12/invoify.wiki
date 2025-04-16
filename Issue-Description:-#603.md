# Print Invoice Immediately ([#603](https://github.com/al1abb/invoify/issues/603))

## Issue Description & Requirements

Issue [#603](https://github.com/al1abb/invoify/issues/603) is a request for a feature that improves the user experience while using Invoify: the ability to generate an invoice immediately and locally from the user's browser. 

Currently, to generate an invoice PDF, users need to send their invoice's data to a server, thus users may feel uncomfortable sending sensitive data such as phone numbers, addresses, payment information, order details, etc., to a public server, worrying that the server may log their personal data and potentially leak it.

Besides improving users' data protection, a local implementation of invoice generation would also be beneficial when it comes to saving users' time: Immediately generating the PDF avoids users having to wait for the server or retry multiple times when the server is busy and often failing. While I was personally testing the deployed demo, it failed several times with `504 Gateway Timeout` errors.

From the owner's point of view, offering a way to generate invoices locally without hitting a server would cut service providers' hosting costs. When a portion of users generate invoices on their browsers with a local implementation, the pressure on the server-side is lowered and service providers can save money. 

## Changes to the source code

This feature was implemented by changing 3 source files (more details available on the opened [pull request](https://github.com/al1abb/invoify/pull/658/files)):

 - Related to UI:
   - app/components/invoice/InvoiceActions.tsx -> Added Button to call the local invoice generation function

![image](https://github.com/user-attachments/assets/17e11405-82e9-49d9-ad7d-9ca44cc07b28)

![image](https://github.com/user-attachments/assets/8975ca3b-8df4-4254-9115-d0a4be1f4a94)


   - hooks/useToasts.tsx -> Added Toast for success or error messages when generating the invoice

![image](https://github.com/user-attachments/assets/39d19d5e-6757-4fe3-81bf-4962182497de)


 - Related to Invoice Generation:
   - contexts/InvoiceContext.tsx -> Added the local invoice generation function to the invoice context, allowing this function to be reused 

![image](https://github.com/user-attachments/assets/b3ffed1a-a635-45ec-94ef-15813bdbfc72)
![image](https://github.com/user-attachments/assets/ffcbf0ab-d81e-43cc-a0a1-3cddbf4055c1)


## Design of the fix

```mermaid
sequenceDiagram
    participant User
    participant InvoiceActions
    participant InvoiceContext
    participant Toasts

    User->>InvoiceActions: Click "Generate PDF" button
    InvoiceActions->>InvoiceContext: Execute handleSubmit(printPdfImmediatelyAndPrivately)
    InvoiceContext->>InvoiceContext: Render invoice HTML using ReactDOMServer
    InvoiceContext->>InvoiceContext: Open new window for printing
    alt Popup blocked or error occurs
        InvoiceContext->>Toasts: Invoke printPdfImmediatelyAndPrivatelyError(error)
    end
```