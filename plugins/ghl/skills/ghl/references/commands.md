# ghl command reference

Generated from ghl 2026.12.8 (GHL API snapshot 2026-12-08). Do not edit by hand; run `npm run skill-docs`.

Markers: **[--yes]** refuses to run without `--yes` (reaches real people, publishes, or deletes; may depend on the options given). **[write]** changes data, so it runs on one profile at a time. **[agency]** needs an agency profile.

Every command also takes the global options: `-p <profile>`, `--profiles a,b`, `--all-profiles` (reads only), `-l <locationId>`, `-q key=value`, `--set key=value`, `--data <json|@file>`, `--dry-run`, `--yes`, `--compact`, `--api-version <v>` (e.g. `v3`).

## locations

- `ghl locations get`  
  Sub-account details
- `ghl locations custom-fields [--model contact|opportunity|all]`  
  Custom field definitions
- `ghl locations custom-field-create --name "Budget" --type TEXT|LARGE_TEXT|NUMERICAL|PHONE|MONETORY|CHECKBOX|SINGLE_OPTIONS|MULTIPLE_OPTIONS|FLOAT|TIME|DATE|TEXTBOX_LIST|FILE_UPLOAD|SIGNATURE|RADIO [--model contact|opportunity] [--placeholder text] [--data field.json]`  
  Create a custom field; pass dropdown options and other extras with --set / --data **[write]**
- `ghl locations custom-field-update <id> --name "Budget" [--placeholder text] [--position 0] [--data field.json]`  
  Rename or change a custom field (GHL needs --name every time) **[write]**
- `ghl locations custom-field-delete <id> --yes`  
  Delete a custom field and the values stored in it **[--yes]** **[write]**
- `ghl locations tags`  
  All contact tags in the sub-account
- `ghl locations list [--limit 100] [--skip 0] [--email x]`  
  All sub-accounts in the agency **[agency]**
- `ghl locations custom-values`  
  Custom values (account-wide merge fields)
- `ghl locations custom-value-create --name "Booking link" --value https://...`  
  Create a custom value **[write]**
- `ghl locations custom-value-update <id> --name "Booking link" --value https://...`  
  Change a custom value; every live email, page and workflow using it changes too (GHL needs both name and value) **[--yes]** **[write]**
- `ghl locations custom-value-delete <id> --yes`  
  Delete a custom value **[--yes]** **[write]**

## contacts

- `ghl contacts search [--query text] [--limit 20 (max 500)] [--page 1 | --search-after <sortValues>] [--data filters.json]`  
  Search contacts (name, email, phone). Past 10,000 results, page with --search-after, passing the last result's searchAfter values
- `ghl contacts count [--query text] [--data filters.json]`  
  How many contacts match (same filters as search)
- `ghl contacts lookup (--email x | --phone +61...)`  
  Find contacts by exact email or phone (v3)
- `ghl contacts list [--query text] [--limit 20] [--start-after-id id]`  
  List contacts (GHL has deprecated this endpoint; prefer `contacts search`)
- `ghl contacts get <contactId>`  
  One contact
- `ghl contacts create [--first] [--last] [--email] [--phone] [--tag a,b] [--data custom.json]`  
  Create a contact **[write]**
- `ghl contacts update <contactId> [same flags as create]`  
  Update a contact (note: --tag replaces all tags) **[write]**
- `ghl contacts upsert [same flags as create]`  
  Create or update by email/phone match **[write]**
- `ghl contacts delete <contactId> --yes`  
  Delete a contact **[--yes]** **[write]**
- `ghl contacts tag-add <contactId> --tag a,b`  
  Add tags **[write]**
- `ghl contacts tag-remove <contactId> --tag a,b`  
  Remove tags **[write]**
- `ghl contacts tasks <contactId>`  
  Tasks on a contact
- `ghl contacts task-add <contactId> --title "Call back" --due 2026-10-10T09:00:00+10:00 [--body] [--assigned-to]`  
  Add a task **[write]**
- `ghl contacts notes <contactId>`  
  Notes on a contact
- `ghl contacts note-add <contactId> --body "Spoke today"`  
  Add a note **[write]**
- `ghl contacts workflow-add <contactId> --workflow <id> --yes`  
  Enrol in a workflow (it may message the contact) **[--yes]** **[write]**
- `ghl contacts workflow-remove <contactId> --workflow <id>`  
  Remove from a workflow **[write]**

## opportunities

- `ghl opportunities pipelines`  
  Pipelines and their stages
- `ghl opportunities search [--query] [--pipeline] [--stage] [--status open|won|lost|abandoned|all] [--contact] [--limit] [--page]`  
  Search deals
- `ghl opportunities get <opportunityId>`  
  One deal
- `ghl opportunities create --pipeline <id> --stage <id> --name "Deal" --contact <id> [--value 5000] [--status open]`  
  Create a deal **[write]**
- `ghl opportunities update <opportunityId> [--stage] [--pipeline] [--status] [--value] [--name] [--assigned-to]`  
  Update or move a deal **[write]**
- `ghl opportunities status <opportunityId> --status won|lost|open|abandoned`  
  Set deal status **[write]**
- `ghl opportunities delete <opportunityId> --yes`  
  Delete a deal **[--yes]** **[write]**

## users

- `ghl users list`  
  Users in the sub-account
- `ghl users search [--query text] [--limit 25]`  
  Users across the agency **[agency]**

## workflows

- `ghl workflows list`  
  Workflows in the sub-account

## forms

- `ghl forms list`  
  Forms in the sub-account
- `ghl forms submissions [--form <id>] [--limit 20] [--page 1] [--start 2026-10-01] [--end 2026-10-07]`  
  Form submissions

## conversations

- `ghl conversations search [--contact id] [--query text] [--status all|read|unread|starred|recents] [--limit 20] [--assigned-to id]`  
  Find conversations
- `ghl conversations messages <conversationId> [--limit 20] [--type TYPE_SMS,TYPE_EMAIL] [--last-message-id id]`  
  Messages in a conversation
- `ghl conversations message <messageId>`  
  One message (for an email message ID use `conversations email`)
- `ghl conversations email <emailMessageId>`  
  One email: status, from/to, subject, body
- `ghl conversations email-cancel <emailMessageId> --yes`  
  Cancel a scheduled email (check `conversations email` after; GHL can lag) **[--yes]** **[write]**
- `ghl conversations send --type SMS|Email|WhatsApp|IG|FB|Custom|Live_Chat --contact <id> (--message text | --html "<p>..</p>") [--subject] [--schedule 2026-10-08T09:00:00+10:00] --yes`  
  Send a message to a real contact **[--yes]** **[write]**

## calendars

- `ghl calendars list`  
  Calendars in the sub-account
- `ghl calendars events --start 2026-10-01 --end 2026-10-08 (--calendar id | --user id | --group id)`  
  Appointments in a date range
- `ghl calendars free-slots <calendarId> --start 2026-10-08 --end 2026-10-15 [--timezone Australia/Brisbane]`  
  Open booking slots
- `ghl calendars appointment <eventId>`  
  One appointment
- `ghl calendars book --calendar <id> --contact <id> --start 2026-10-08T10:00:00+10:00 [--end ...] [--title] [--status confirmed] --yes`  
  Book an appointment (may notify the contact) **[--yes]** **[write]**
- `ghl calendars appointment-notes <appointmentId> [--limit 10] [--offset 0]`  
  Notes on an appointment

## payments

- `ghl payments transactions [--contact id] [--start 2026-10-01] [--end 2026-10-07] [--limit 20] [--offset 0] [--search text]`  
  Payment transactions
- `ghl payments orders [--contact id] [--limit 20] [--offset 0]`  
  Orders
- `ghl payments order <orderId>`  
  One order
- `ghl payments invoices [--status paid|sent|draft|...] [--limit 20] [--offset 0] [--contact id]`  
  Invoices
- `ghl payments invoice <invoiceId>`  
  One invoice
- `ghl payments products [--limit 20] [--offset 0] [--search text]`  
  Products

## emails

- `ghl emails templates [--search text] [--name] [--limit] [--offset] [--archived true]`  
  Email templates
- `ghl emails template-create --type html|builder|blank|folder|import --name "Welcome" [--title] [--parent id] [--import-provider mailchimp --import-url url]`  
  Create an email template **[write]**
- `ghl emails template <templateId>`  
  One email template with its content (v3)
- `ghl emails template-update <templateId> [--name] [--subject] [--preview-text] [--from-name] [--from-email] [--html "<p>..</p>" | --html-file t.html] [--editor-type html] [--archived true|false] [--folder id]`  
  Edit an email template (v3) **[write]**
- `ghl emails template-delete <templateId> --yes`  
  Delete an email template (v3) **[--yes]** **[write]**
- `ghl emails campaigns [--status all|sent|draft|scheduled|...] [--search text] [--limit 20] [--offset 0]`  
  Email campaigns (v3)
- `ghl emails campaign <campaignId>`  
  One email campaign (v3)
- `ghl emails campaign-stats <sourceId> [--source email-campaigns|workflow-campaigns|bulk-actions] [--step workflowActionId]`  
  Opens, clicks, bounces for a sent campaign, workflow email or bulk send; drafts return "Invalid sourceId" (v3)

## blogs

- `ghl blogs sites [--limit 10] [--skip 0] [--search text]`  
  Blog sites
- `ghl blogs posts --blog <id> [--status PUBLISHED|SCHEDULED|ARCHIVED|DRAFT] [--search text] [--limit 10] [--offset 0]`  
  Posts in a blog
- `ghl blogs authors [--limit 50] [--offset 0]`  
  Blog authors
- `ghl blogs categories [--limit 50] [--offset 0]`  
  Blog categories
- `ghl blogs slug-check <slug> [--post <postId>]`  
  Is a URL slug free?
- `ghl blogs post-create --blog <id> --title --slug --status DRAFT (--html "<p>..</p>" | --html-file post.html) --description --image url --image-alt --author <id> --category id,id --published-at 2026-10-08`  
  Create a blog post (PUBLISHED/SCHEDULED needs --yes) **[--yes]** **[write]**
- `ghl blogs post-update <postId> [same flags as post-create; GHL may require every field, not just the changed ones]`  
  Update a blog post (PUBLISHED/SCHEDULED needs --yes) **[--yes]** **[write]**

## social

- `ghl social accounts`  
  Connected social accounts
- `ghl social posts --from 2026-09-01 --to 2026-10-07 [--type all|scheduled|draft|published|failed] [--accounts id,id] [--limit 10] [--skip 0]`  
  Social posts in a date range
- `ghl social post <postId>`  
  One social post
- `ghl social post-create --account id,id --user <userId> --summary "text" [--type post|story|reel] [--status draft] [--media url,url] [--schedule 2026-10-08T09:00:00+10:00]`  
  Create a social post (non-draft needs --yes) **[--yes]** **[write]**
- `ghl social post-edit <postId> --type post [--summary] [--status] [--media] [--schedule]`  
  Edit a social post (non-draft needs --yes) **[--yes]** **[write]**
- `ghl social stats --profile-id id,id [--platform facebook,instagram]`  
  Last 7 days of social analytics

## media

- `ghl media list [--type file|folder] [--query text] [--folder id] [--limit 20] [--offset 0] [--sort-by createdAt] [--sort-order desc]`  
  Files and folders in the media library
- `ghl media upload <file> | --url https://... [--name "Display name"] [--folder id]`  
  Upload a file (or import one from a URL) to the media library **[write]**
- `ghl media folder-create --name "Ads" [--folder parentId]`  
  Create a media folder **[write]**
- `ghl media delete <fileId> --yes`  
  Delete a media file or folder **[--yes]** **[write]**

## objects

- `ghl objects list`  
  Object schemas (standard and custom)
- `ghl objects get <schemaKey> [--fields true]`  
  One object schema, optionally with its fields
- `ghl objects search <schemaKey> [--query text] [--limit 20] [--page 1]`  
  Search records of an object
- `ghl objects record <schemaKey> <recordId>`  
  One record
- `ghl objects record-create <schemaKey> --prop key=value [--prop ...] [--data record.json]`  
  Create a record **[write]**
- `ghl objects record-update <schemaKey> <recordId> --prop key=value [--data record.json]`  
  Update a record **[write]**
- `ghl objects record-delete <schemaKey> <recordId> --yes`  
  Delete a record **[--yes]** **[write]**

## voice

- `ghl voice agents [--query text] [--page 1] [--page-size 10]`  
  Voice AI agents
- `ghl voice agent <agentId>`  
  One Voice AI agent (prompt, voice, actions)
- `ghl voice calls [--agent id] [--contact id] [--start 2026-11-01] [--end 2026-11-08] [--call-type LIVE|TRIAL] [--page 1] [--page-size 10]`  
  Voice AI call logs
- `ghl voice call <callId>`  
  One call log with transcript and summary

## ai

- `ghl ai agents [--query text] [--limit 20] [--start-after id]`  
  Conversation AI (chat) agents for the token's sub-account
- `ghl ai knowledge-bases [--query text] [--limit 20]`  
  Knowledge bases used by the AI agents
- `ghl ai faqs <knowledgeBaseId> [--limit 20]`  
  FAQs in a knowledge base

## api

- `ghl api <GET|POST|PUT|PATCH|DELETE> <path> [-q k=v] [--data <json|@file>] [--api-version 2021-04-15] [--read] [--yes]`  
  Any GHL endpoint (`--api-version v3` for v3-only ones). `{locationId}` in the path is filled from the profile. Non-GET needs `--yes` unless `--read` marks it as a search. **[--yes]**

## auth

- `ghl auth list`: saved profiles, default marked `*`, whether each token is present
- `ghl auth test [name]`: check one or every saved token against GHL
- `ghl auth add <name> --location <id> [--label] | --agency --company <id>`: user runs this themselves; the token prompt is hidden
- `ghl auth default <name>` / `ghl auth remove <name>`
