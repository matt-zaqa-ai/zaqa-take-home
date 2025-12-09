## Introduction

Your company receives messy contact records from multiple vendors (CSV uploads, scraped webforms, etc.). Each vendor uses different field names and formats.

You want to build a small Contact Intake & Review System that:
1.	Accepts raw contact data in a messy format
2.	Normalizes it into a canonical internal shape
3.	Supports filtering & routing contacts into “queues” based on rules
4.	Tracks revisions whenever a user edits a normalized contact
5.	Exposes a simple UI to list, filter, and edit contacts

There is example data in test_contacts.jsonl to help get you started.

## Data Model

You should model at least the following:

1. RawContact – what comes in from vendors, stored as-received (for auditability). Minimal fields include:
```
id
vendor_name (e.g. "VendorA", "VendorB")
payload (the original JSON blob or text)
received_at
```

2. NormalizedContact – your canonical internal representation. Minimal fields include:
```
id
raw_contact_id (Maps to RawContact.id)
full_name
email
phone
country
status (e.g. "new", "in_review", "approved")
queue (e.g. "sales", "support", "spam")
```

3. ContactRevision – a log of changes to NormalizedContact. The model for this is left up to you.

Feel free to tweak field names, but you must clearly separate raw, normalized, and revisions.

## Data Cleanup & Normalization

Implement an API endpoint that accepts one or more raw contact records and:
- Stores the raw form in RawContact
- Produces a normalized record in NormalizedContact

You should demonstrate cleanup / normalization logic. For example:
- Vendor A sends { "name": "John Smith", "mail": "john@x.com", "PhoneNo": "+1 (614) 555-1234", "Country": "US" }
- Vendor B sends { "first_name": "Jane", "last_name": "Doe", "emailAddress": "jane@example.org", "phone": "0044 20 7946 0958", "country_name": "United Kingdom" }

Your normalization logic might:
- Map vendor fields to canonical fields (mail → email, PhoneNo → phone, etc.)
- Normalize phone numbers to a consistent format (e.g. E.164 or a standard local format)
- Normalize countries (e.g. "US", "USA", "United States" all → "United States")

You don’t need to be perfect; demonstrate that you thought about and implemented some non-trivial normalization.

## Filtering & Routing

Implement routing rules that assign each NormalizedContact to a queue. For example:
- If email ends in a corporate domain (not gmail.com, yahoo.com, etc.), route to "sales".
- If country is not in an allowed list, route to "spam".
- Otherwise, route to "support".

Think about how you would model these rules to make them adjustable across time.

Expose an API endpoint such as:
- GET /contacts?queue=sales&status=new
- Returns a list of normalized contacts filtered by queue and/or status.

Filtering/routing is where you show you can structure data-processing logic cleanly.

## Revision Tracking

When a user edits a normalized contact (e.g. fixes the email, changes the queue):
- The current state of NormalizedContact must be updated
- A new ContactRevision must be created capturing:
- The before and after states
- The timestamp
- Who made the change (can be a dummy string)

Implement an endpoint such as:
- PUT /contacts/{id} – updates fields on the normalized contact and records a revision.

You don’t need full auth/identity; changed_by can be passed as part of the request body or a dummy constant.

## UI Component

Build a minimal UI (single page is fine) that demonstrates:
- Fetching and listing normalized contacts, with:
  - A filter control (e.g. dropdown for queue or status)
  - A table or list of contacts showing basic fields
  - Clicking a contact shows a detail/edit view, where:
  - The user can edit at least some fields (full_name, email, phone, queue, status)
  - Changes are submitted via your API and reflected in the UI

Nice-to-have (optional, if you have time):
- Show revision history for a contact (list of past versions with timestamps).
- Basic input validation (e.g. email format).

Don’t overthink styling; keep it simple but readable. The goal is to see if you can wire the frontend to the backend cleanly.

##  Deliverables
- The codebase (backend + frontend) with minimal setup instructions.
  - Note: You'll need a database for all of this to work. Include how to get the database up and working in the setup instructions. The goal here is that we can stand the whole thing up and use it.
- PRs demonstrating how you'd ship this work if it was real day-to-day work. In other words, this cannot be one large git commit. Decompose it in ways that's meaningfully reviewable by a human!
- A short README describing:
  - Tech stack
  - How to run the backend and frontend
  - Sample API calls or a short walkthrough
- Tests are expected, especially around normalization and revisions.

## Tips
- This doesn’t need to be production-grade, but it should be something you’d be willing to check into a real repo.
- You may use any reasonable tech stack (e.g. Python+FastAPI+Postgres + React, Node+Express+SQLite+React, etc.). The focus is on design and code structure, not specific framework choice.
- Use a coding assistant. It's part of the job and is certainly permitted for this task. The coding assistant can do a LOT of the leg work here. What we want to understand is that you understand the right kind of abstractions and how to guide and critique the assistants work