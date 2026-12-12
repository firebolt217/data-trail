# Data Trail

See where your personal data went, and get it deleted.

Data Trail has two connected views in one web app:

- **Personal view.** A person opens the data export a company gives them (Instagram, Facebook, Google, TikTok, LinkedIn and others). Every piece of data is labelled by what it is, where it came from, who it is about, how sensitive it is and whether it can be deleted, with the reason. The person can then write and track requests to companies.
- **Company view.** The privacy team of Cedar & Pine Outfitters, a fictional store, works those requests: verify the person, find their data in every system, decide what to delete or keep, and answer within 30 days.

## Personal view

- **Read an export in the browser.** Choose a ZIP file or an unzipped folder. Nothing is uploaded.
- **A label on every piece of data.** Data Trail reads the column names and values inside each file, so it can tell your birth date from your IP address or your message text. Each piece gets:
  - **What it is:** for example email address, birth date, message text, or a trait the company guessed
  - **Origin:** provided, observed, inferred, or from other companies
  - **Who it is about:** you, other people (like your contacts and connections), or both
  - **Sensitivity:** high only when it is on Canada's or California's legal list of sensitive information, or points to something on those lists
  - **Can you delete it?** You can, partly, needs a request, hard to delete, or ask each company, with the reason and how
- **Clues to sensitive topics.** Flags guesses, causes and company names that point to health, religion, politics, money troubles and other sensitive topics.
- **Pattern checks.** Spots emails, phone numbers, card numbers, government ID numbers, IP addresses and map coordinates by their shape, the way data loss prevention tools do, and masks card and ID numbers when shown.
- **Where it came from.** Shows the companies that sent your activity to a platform, and the advertisers that uploaded a list with your details.
- **Requests.** Writes copy, delete, stop-sharing and correction letters under Canada's PIPEDA, the EU and UK GDPR, or California's CCPA. Tracks each deadline and drafts a follow-up when a company is late.
- **What this app keeps.** Lists everything the app stores on the device, with a delete button for each part and one for all of it.

## Company view

- A request queue with a 30-day deadline on every request
- Identity checks, with a code sent only to the email on file
- A search across 8 systems, including a partner's shared copy and backups
- A retention rule for each kind of data. Keeping anything needs a reason.
- A plain-language answer, then a closed record with no names or emails
- A data inventory, a data map, an audit log and reports

## Try the full loop

1. In the personal view, open Requests and send Cedar & Pine a deletion request as `grace.park@example.com`.
2. In the company view, open the new request and send a verification code.
3. Back in the personal view, enter the code from Cedar & Pine's message.
4. In the company view, search, decide each item and send the answer.
5. Read the answer in the personal view, and see Grace's row empty out in the data map.

No export of your own? Use **Try a sample export**. It loads a sample export for a fictional person.

## Privacy by design

- No server and no accounts. Everything runs in the browser.
- The page loads nothing from other websites: no fonts, scripts, trackers or analytics.
- Exports are read in memory and never saved. Card and ID numbers are masked when shown.
- ZIP files are read in place. Only the small data files are opened, using the browser's built-in decompression, so large exports still work.
- Requests and messages are saved in the browser's own storage, and one click deletes all of it.

## Limits

- Data Trail cannot delete data inside real companies. It writes and tracks the requests, and each company deletes its own copy.
- Cedar & Pine Outfitters, its customers and the sample export are fictional.
- Export formats change. Files the app cannot sort show up as Other data.
- The letters and retention rules are templates, not legal advice.

## Run it

Open `index.html` in any modern browser. There is nothing to install or build.

Built by Hasan Merchant.
