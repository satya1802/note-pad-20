# Planning

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
### EPIC-001 · approved · source: planning:EPIC-001

Email-and-password account access: registration with verification, sign-in, password reset, and sign-out/session expiry.

Covers the full authentication lifecycle: registration with hashed password storage and email verification; sign-in as the sole method (no social/SSO); password reset without revealing account existence; session expiry and explicit sign-out ending access to notes.

**Related:** US-001, US-002, US-003, US-004, US-005

### EPIC-002 · approved · source: planning:EPIC-002

Core note management: create, rich-text format, edit, and delete private notes.

Users create and edit notes with rich text formatting (bold, headings, lists, links); deleted notes move to trash rather than being removed outright. Image/file attachments are explicitly out of scope for this version.

**Related:** US-006, US-007, US-008, US-009

### EPIC-003 · approved · source: planning:EPIC-003

Automatic saving of note changes with a visible last-edited timestamp.

Notes save automatically without an explicit save action, with save confirmation and connection-loss messaging; each note displays a last-edited timestamp that updates on every auto-saved change. The app is always-online; offline access/background sync are out of scope.

**Related:** US-010, US-011

### EPIC-004 · approved · source: planning:EPIC-004

Tickable to-do checklists embedded within notes.

Users add checklists with tickable items inside notes and toggle done/not-done state, which is saved and preserved. Checklist items are simple to-dos with no due dates, reminders, or notifications.

**Related:** US-012, US-013

### EPIC-005 · approved · source: planning:EPIC-005

Listing, tagging, filtering, and full-text search of a user's own notes.

Users view their own note list (with empty state), attach/remove tags, filter by tag, and search full text -- all scoped strictly to their own notes with no folder hierarchy.

**Related:** US-014, US-015, US-016, US-017

### EPIC-006 · approved · source: planning:EPIC-006

Restorable trash for deleted notes, including permanent deletion.

Deleted notes move to a trash view separate from active notes; users can restore a note with content/formatting/tags intact, or permanently delete it after confirmation.

**Related:** US-018, US-019, US-020

### EPIC-007 · approved · source: planning:EPIC-007

Responsive web-only delivery, free access, and strict per-user note privacy.

Delivered as a responsive web app for desktop and mobile browsers with no native app; fully free with no payment/billing/subscription prompts; each user's notes are private with no sharing or collaboration option.

**Related:** US-021, US-022, US-023
<!-- sdlc:auto:end narrative -->
