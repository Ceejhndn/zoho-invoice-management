# Customer Management with Zoho Invoice

## Overview

A practice project in which I used Zoho Invoice to set up and organise customer records for **Krischika and Ken**. It is the foundation of my wider invoicing project, because a customer record is needed before preparing a quote or an invoice.

All public customer details are sample or hidden data.

## Objectives

1. Keep customer records in one central place.
2. Record customer details in a consistent structure.
3. Make customer information easy to find.
4. Reduce repeated typing by reusing saved records on quotes and invoices.
5. Reduce errors and duplicate entries through checks before saving.

## Why Zoho Invoice?

| Business problem | How Zoho Invoice helps |
|---|---|
| Customer details are scattered | Keeps them in one customer list |
| The same details are typed repeatedly | Saved customers can be selected on quotes and invoices |
| Records are hard to find | Customers can be searched |
| Billing and payments are hard to follow | Links customers to invoices and recorded payments |

## Data Collection and Quality

| Field | Purpose | Quality check |
|---|---|---|
| Display name | Identifies the customer (required by Zoho Invoice) | Correct spelling, consistent capitals |
| Customer type | Business or individual | Matches the customer |
| Email | Sending quotes and invoices | Valid format, no spaces |
| Phone | Direct contact | Consistent format with country code |
| Billing address | Billing documents | Complete and in the billing fields |
| Shipping address | Delivery, where needed | Kept separate from billing |

Before adding a customer, search the list by name, email or phone to avoid a duplicate.

### Branching and skip logic

Zoho Invoice is a data-entry and invoicing tool, not a survey builder, so this project does not use survey-style branching. Data quality comes from structured fields, required information and record checks.

## Workflow

1. Open **Customers** in Zoho Invoice.
2. Search for the customer to check whether a record already exists.
3. Select **New** and choose the customer type.
4. Enter the name, contact details and addresses.
5. Review the entries and save.
6. Select the saved customer when creating a quote or invoice.

## Result

The customer list holds seven sample records (Customer A to Customer G). Email addresses and phone numbers are hidden for privacy.

![Customer list in Zoho Invoice](../preview%20customer%20list.jpg)

## From Customer Records to Payment

### Items

I set up 11 items, including TVs, appliances and cars, with descriptions and prices.

![Item list in Zoho Invoice](../preview%20zoho%20items.jpg)

### Quotes

Quote QT-000002 for Customer E (NGN4,590,000) shows the status "Invoiced".

![Quote list in Zoho Invoice](../preview%20zoho%20quotes.jpg)

### Invoices and payments

Three invoices, for Customers A, C and E, are marked as paid with no balance due.

![Invoice list in Zoho Invoice](../preview%20invoicde.jpg)

## Skills Demonstrated

- Customer data entry
- Record organisation
- Item and price setup
- Quoting, invoicing and payment tracking
- Data quality checks
- Privacy-aware documentation
- GitHub documentation

## Tools

- Zoho Invoice
- GitHub
