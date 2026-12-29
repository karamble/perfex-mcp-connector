# Changelog

## 1.1.2 - 2026-12-29

- Every tool result is cleared of credential fields at any depth before it is
  returned: password hashes, reset and verification keys, 2FA state, client
  addresses and public link keys. `customers_get` returned its contacts'
  and `notes_list` the note author's full staff row.
- Migration renumbered to 112 (no schema change).

## 1.1.1 - 2026-12-29

- `invoices_update` takes `cancel_overdue_reminders` (0/1), the admin form's
  switch that stops the automatic overdue reminder emails for one invoice.
- Migration renumbered to 111 (no schema change).

## 1.1.0 - 2026-10-10

- Documents as files: `invoices_pdf`, `estimates_pdf`, `credit_notes_pdf` and
  `proposals_pdf` render through Perfex's own PDF classes (the admin
  download, in the customer's language) and return the file as base64 with
  filename, size and sha256; `expenses_get_receipt` returns an expense's
  stored receipt, the read side of `expenses_attach_receipt`, under the same
  5 MiB cap and confined to the expense upload directory. All five are reads
  under the existing visibility rules; nothing is marked sent or viewed.
  115 tools.
- Migration renumbered to 110 (no schema change).

## 1.0.0 - 2026-09-02

First public release, MIT licensed. Everything below was built and run
privately against Perfex CRM 3.4.1 before this point and ships together:

- 110 tools across customers, contacts, leads, proposals, estimates,
  invoices, payments, credit notes, contracts, subscriptions, expenses, the
  items catalog, tasks, tickets, projects, knowledge base, announcements,
  notes, a staff directory and custom-field discovery.
- Built on the official MCP PHP SDK (`mcp/sdk` 0.8.1), bundled; both the
  handshake protocol era and the 2026-07-28 modern era are served.
- Permission enforcement through Perfex's own `staff_can()` for every call,
  and visibility parity: every read is scoped exactly as Perfex scopes it
  for the key's staff member, from one table (`src/Auth/Visibility.php`),
  fail-closed for anything not in it.
- Three-tier write safety (global write and destructive switches, per-key
  destructive flag, `confirm: true`), per-key IP whitelist and rate limit,
  full audit log with secret and payload redaction.
- Draft-first invoice and estimate creation with line items, recurring
  invoices, explicit payment modes, customer billing details; expense
  tracking with base64 receipt attachments; credit notes with
  apply-to-invoice, refunds, void and unapply; proposals and contracts with
  merge-field rendering kept read-only; subscriptions CRUD without Stripe
  side effects.
- Nothing emails a customer as a side effect; sending is always its own
  named tool.
- `mcp_cli` for headless installs: activate, deactivate, status, upgrade,
  create_key.
