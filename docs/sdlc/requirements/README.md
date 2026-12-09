# Product Requirements

> Maintained by QuorQ AI SDLC. Text between `sdlc:auto` markers is regenerated; anything outside them is yours and is kept.

<!-- sdlc:auto:start narrative -->
## Summary

### REQ-TECH-STACK · approved · source: requirements:technology_stack

Product-owner-approved stack: FastAPI backend, React frontend, PostgreSQL database, hosted on AWS.

Backend: FastAPI 0.115 -- lean Python framework for sign-in and create/edit/delete/list/search of private notes with auto-save; keeps codebase small for a low-cost free product. Cloud: AWS -- always-online hosting plus managed PostgreSQL (RDS) with backups in one account. Database: PostgreSQL 16 -- stores notes, tags, checklists and trash as structured records; built-in full-text search covers cross-note search without a separate search engine; single dependable store keeps costs low given no sharing and modest scale. Frontend: React 19 -- supports the responsive, live-editing experience (rich text, tickable checklists, auto-save, instant tag filtering) and has mature rich-text editor libraries available.

### REQ-SERVICES · approved · source: requirements:services

One external runtime service approved: SendGrid for transactional email (verification and password reset).

Email: SendGrid (SaaS, env var SENDGRID_API_KEY). Accounts rely on email verification and password reset, so the app needs reliable transactional email delivery; SendGrid is a managed sender built for this. API key required: SENDGRID_API_KEY (value not provided -- use placeholder such as <sendgrid-api-key> at setup).

### REQ-SCOPE · approved · source: requirements:scope

Defines what is built (lightweight private note-taking web app) versus explicitly excluded capabilities.

In scope: email/password sign-in to a private account; rich text note editor (bold, headings, lists, links); to-do checklists with tickable items; create/edit/delete notes; auto-save with last-edited timestamp; list of own notes; tag labels with filter-by-tag; full-text search; email/password as the only sign-in method; responsive web app for desktop and mobile; free to use with no payment or billing. Out of scope: image and file attachments on notes; offline access and background sync of notes. Delivery scope: lightweight. Requirements version: 1.

### REQ-FEAT-SIGNIN · approved · source: requirements:functional:Sign-in & accounts

Email/password account lifecycle: register, verify email, sign in, reset password, sign out.

Register with email and password: rejected if email already registered or password fails stated rules; user told to verify email before sign-in. Verify email address: activation via link; unverified users cannot sign in and can resend verification. Sign in with email and password: verified users reach their note list; email/password is the only sign-in method, no social/SSO. Reset a forgotten password: reset link sent to registered email; new password meeting rules replaces old one. Sign out: ends session, requiring re-sign-in to reach notes.

### REQ-FEAT-NOTES · approved · source: requirements:functional:Writing notes

Core note creation, rich-text formatting, editing, and deletion.

Create a new note: empty private note opens for editing, appears in list with last-edited time once saved. Format note text: bold, headings, bulleted/numbered lists, links, preserved on reopen; links shown as working links; no image/file attach/embed option. Edit an existing note: changes saved and shown on next open. Delete a note: removes from active list and moves to trash.

### REQ-FEAT-CHECKLIST · approved · source: requirements:functional:Checklists

Tickable to-do checklists embedded within notes.

Add a checklist to a note: items shown with tickable checkbox, saved with the note; no due dates, reminders, or notifications. Tick and untick checklist items: done/not-done state saved and preserved when note is reopened.

### REQ-FEAT-AUTOSAVE · approved · source: requirements:functional:Auto-save & timestamps

Automatic saving of note changes and visible last-edited timestamps.

Auto-save note changes: changes save automatically without a save button; user sees save confirmation; latest changes present on reopen. Show last-edited time: timestamp shown in list and when note is open, updating to the time of the latest auto-saved change.

### REQ-FEAT-FINDING · approved · source: requirements:functional:Finding notes

Viewing, tagging, filtering, and full-text searching of a user's own notes.

View my list of notes: shows only the signed-in user's notes with identifying info and last-edited time; empty state invites first note creation. Add and remove tags: tags attached/removed from notes, saved and shown. Filter notes by tag: shows only notes with chosen tag, filter clearable. Search notes by full text: shows only own notes containing the searched text; clear no-results state when nothing matches.

### REQ-FEAT-TRASH · approved · source: requirements:functional:Trash & restore

Soft-delete workflow: trash view, restore, and permanent delete.

View notes in trash: deleted notes listed separately from active notes. Restore a note from trash: returns to active list with content, formatting, and tags intact. Permanently delete a note: after confirmation, note no longer appears in trash or active list.

### REQ-FEAT-ACCESS · approved · source: requirements:functional:App access & privacy

Cross-browser responsive access, free usage, and strict note privacy.

Use the app on any browser: works entirely via web browser on desktop and mobile, layout adapts, all features usable; no native iOS/Android app. Use the app free of charge: full feature access with no payment, billing, or paywall. Keep notes private: notes visible only to their owner, no sharing, invitation, or collaboration option.

### NFR-001 · approved · source: requirements:nfr:NFR-001

Passwords must be stored only as hashes, never plain text.

[security] Applies at account creation and after password reset: passwords stored only in hashed form, never as plain text.

### NFR-002 · approved · source: requirements:nfr:NFR-002

Sessions must expire after a period, and sign-out must end the session immediately.

[security] A signed-in session expires after a period of time; signing out ends the session immediately so another device user cannot reach notes without signing in again.

### NFR-003 · approved · source: requirements:nfr:NFR-003

Sign-in failure messages must not reveal which field (email or password) was wrong.

[security] When sign-in fails, the error message must not indicate whether the email or the password was incorrect.

### NFR-004 · approved · source: requirements:nfr:NFR-004

Verification and password-reset links must be single-use and time-limited.

[security] Email verification links and password reset links can be used only once and expire after a period; a used or expired link is refused and the user is offered a way to request a new one.

### NFR-005 · approved · source: requirements:nfr:NFR-005

Password reset flow must not reveal whether an email address has an account.

[privacy] A password reset request always tells the user to check their inbox, whether or not the email address is registered, avoiding disclosure of which addresses have accounts.

### NFR-006 · approved · source: requirements:nfr:NFR-006

Notes must be visible only to their owner across viewing, listing, searching, and filtering.

[privacy] Each user only ever sees notes belonging to their own account; another user's notes must never appear in their list or search/filter results.

### NFR-007 · approved · source: requirements:nfr:NFR-007

App must be always-online with backed-up, managed storage.

[availability] The app is hosted so users can reach their notes any time; notes are kept in a managed database with backups so users do not lose their notes.

### NFR-008 · approved · source: requirements:nfr:NFR-008

Users must get clear feedback on save status and connection loss.

[usability] While connected, note changes save automatically with visible save confirmation; if the internet connection is lost while editing, the user is told changes cannot be saved until the connection is restored.

### NFR-009 · approved · source: requirements:nfr:NFR-009

App must work responsively on both desktop and mobile browsers.

[compatibility] The app is a responsive web app whose layout adapts to large and small screens, with all note features usable on both desktop and mobile browsers.

### NFR-010 · approved · source: requirements:nfr:NFR-010

Product must remain free with no payment prompts anywhere.

[compliance] The product is free to use; users are never asked for payment details and no paywall, billing, or subscription prompt appears anywhere in the app.
<!-- sdlc:auto:end narrative -->

<!-- sdlc:auto:start summary -->
**Requirements version:** v1  
**Delivery scope:** lightweight  
**Approved:** 2026-12-09

**Capabilities in scope:** Email and password sign-in to a private account, Rich text note editor (bold, headings, lists, links), To-do checklists with tickable checkboxes, Create, edit and delete notes, Auto-save with last-edited timestamp, List of the user's own notes, Tag labels on notes with filter-by-tag, Full-text search across notes, Email and password login as the only sign-in method, Responsive web app for desktop and mobile browsers, Free to use with no payment or billing

**Approved technology stack:**

| Layer | Choice | Rationale |
|---|---|---|
| backend | FastAPI | The work here is straightforward: sign-in, and create/edit/delete/list/search of private notes with auto-save. FastAPI is a lean Python framework that serves these JSON endpoints quickly and keeps the codebase small, which fits a free product where running costs and maintenance effort should stay low. |
| cloud | AWS | An always-online cloud notepad needs reliable hosting for the app and a managed database with backups so users never lose notes. AWS covers all of this in one account with managed PostgreSQL (RDS) and room to grow, which suits a product meant to be available any time users reach for it. |
| database | PostgreSQL | Each user's notes, tags, checklists and trash are structured records that PostgreSQL stores reliably, and its built-in full-text search covers the search-across-your-notes requirement without adding a separate search engine. One dependable store for a product with no sharing and modest scale keeps the whole thing cheap to run. |
| frontend | React | Your product is a responsive web app for desktop and mobile browsers with a live editing experience — rich text, tickable checklists, auto-save and instant tag filtering. React handles this kind of interactive, constantly-updating single page well, and its ecosystem has mature rich-text editors you can drop in rather than build from scratch. |
<!-- sdlc:auto:end summary -->

<!-- sdlc:auto:start epics -->
## EPIC-001: Account Access and Authentication

Email-and-password sign-in to a private account, including registration with email verification, password reset, and sign-out. Email and password is the only sign-in method. Sessions expire, and signing out ends the session. Passwords are stored hashed, never in plain text. This epic surfaces the assumption that authentication is email/password with verification and reset, and that there are no other sign-in methods at this scope.

### US-001: Register with email and password

**Priority:** critical

> As a new visitor, I want to create a private account using my email address and a password, so that I have my own space to keep notes that only I can see.

| ID | Given | When | Then |
|---|---|---|---|
| AC-001 | I am on the registration screen and not signed in | I enter a valid, unused email address and a password that meets the stated requirements and submit | my account is created, my password is stored only in hashed form, and I am told to verify my email before I can sign in |
| AC-002 | I am on the registration screen | I enter an email address that already has an account | registration is rejected with a message that the email is already registered, and no duplicate account is created |
| AC-003 | I am on the registration screen | I enter a password that does not meet the stated requirements, such as <too-short-password> | registration is rejected and I see what the password must contain |

### US-002: Verify email address

**Priority:** high

> As a newly registered user, I want to confirm ownership of my email address, so that my account is activated and secured to an address I control.

| ID | Given | When | Then |
|---|---|---|---|
| AC-004 | I have registered and received a verification email | I open the verification link while it is still valid | my email is marked verified and I can sign in |
| AC-005 | I have an unverified account | I try to sign in | sign-in is refused with a message that I must verify my email first, and I am offered a way to resend the verification email |
| AC-006 | I have a verification link that has already been used or has expired | I open that link | verification fails with a clear message and I am offered a way to request a new link |

### US-003: Sign in with email and password

**Priority:** critical

> As a registered user, I want to sign in with my email and password, so that I can reach my private notes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-007 | I have a verified account | I enter my correct email and password | I am signed in and taken to my list of notes |
| AC-008 | I am on the sign-in screen | I enter an email or password that does not match | sign-in is refused with a message that does not reveal which field was wrong |
| AC-009 | email and password is the only sign-in method offered | I view the sign-in screen | no other sign-in option (such as social or single sign-on) is presented |

### US-004: Reset a forgotten password

**Priority:** high

> As a user who has forgotten my password, I want to reset it via my email address, so that I can regain access to my notes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-010 | I am on the sign-in screen and cannot remember my password | I request a password reset for my registered email | a reset link is sent to that email and I am told to check my inbox, whether or not the email is registered |
| AC-011 | I have a valid password reset link | I open it and set a new password that meets the stated requirements | my password is updated, stored only in hashed form, and I can sign in with the new password |
| AC-012 | I have used or let expire a password reset link | I open that link again | the reset is refused and I am offered a way to request a new link |

### US-005: Sign out and session expiry

**Priority:** high

> As a signed-in user, I want my session to end when I sign out and to expire after a period, so that no one else using the device can reach my private notes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-013 | I am signed in | I choose to sign out | my session ends and I must sign in again to reach any of my notes |
| AC-014 | my session has passed its expiry period | I try to continue using the app | I am treated as signed out and asked to sign in again |

## EPIC-002: Note Creation and Rich Text Editing

Core note management: users create, edit, and delete notes written in rich/formatted text supporting bold, headings, lists, and links. Notes auto-save and display a last-edited timestamp. Notes are private to their owner. Image and file attachments are out of scope at this version.

### US-006: Create a new note

**Priority:** critical

> As a signed-in user, I want to create a new note, so that I can capture my thoughts in my private space.

| ID | Given | When | Then |
|---|---|---|---|
| AC-015 | I am signed in and viewing my notes | I choose to create a new note | a new empty note is opened for editing and belongs only to me |
| AC-016 | I have created a new note and started typing | the note is saved | it appears in my list of notes with a last-edited time |

### US-007: Write and format note content with rich text

**Priority:** critical

> As a signed-in user, I want to format note text with bold, headings, lists, and links, so that my notes are structured and readable.

| ID | Given | When | Then |
|---|---|---|---|
| AC-017 | I am editing a note | I apply bold, a heading, a bulleted or numbered list, or insert a link | the formatting is applied in the editor and preserved when the note is reopened |
| AC-018 | I have inserted a link into a note | I reopen the note | the link is shown as a working link to its address |
| AC-019 | image and file attachments are out of scope at this version | I use the editor | no option to attach or embed an image or file is offered |

### US-008: Edit an existing note

**Priority:** high

> As a signed-in user, I want to open and change a note I created earlier, so that I can keep my notes up to date.

| ID | Given | When | Then |
|---|---|---|---|
| AC-020 | I have an existing note | I open it and change its text or formatting | the changes are saved and reflected the next time I open the note |

### US-009: Delete a note

**Priority:** high

> As a signed-in user, I want to delete a note I no longer want, so that my list stays relevant.

| ID | Given | When | Then |
|---|---|---|---|
| AC-021 | I am viewing or editing a note | I delete it | the note is removed from my active list and moved to trash |

## EPIC-003: Auto-Save and Last-Edited Timestamp

Notes save automatically as the user types, without an explicit save action, and each note shows when it was last edited. The app is always-online and requires an internet connection; offline access and background sync are out of scope.

### US-010: Auto-save note changes

**Priority:** critical

> As a signed-in user, I want my note to save automatically as I write, so that I never lose my work or have to remember to save.

| ID | Given | When | Then |
|---|---|---|---|
| AC-022 | I am editing a note while connected to the internet | I pause after making changes | the changes are saved automatically without me pressing a save button, and I see confirmation that the note is saved |
| AC-023 | I have edited a note that auto-saved | I close and reopen the note | my latest changes are present |
| AC-024 | the app is always-online and requires a connection | I lose my internet connection while editing | I am informed that changes cannot be saved until the connection is restored |

### US-011: See when a note was last edited

**Priority:** medium

> As a signed-in user, I want each note to show its last-edited time, so that I can tell how recent my notes are.

| ID | Given | When | Then |
|---|---|---|---|
| AC-025 | I have a note that has been saved | I view it in my list or open it | a last-edited timestamp is shown |
| AC-026 | I make and auto-save a further change to a note | the save completes | the last-edited timestamp updates to the time of that change |

## EPIC-004: To-Do Checklists within Notes

Notes can contain to-do checklists with tickable checkboxes. Checklist items are simple tickable to-dos; there are no due dates, reminders, or notifications. This epic surfaces that assumption.

### US-012: Add a checklist to a note

**Priority:** high

> As a signed-in user, I want to add a to-do checklist with tickable items inside a note, so that I can track tasks alongside my notes.

| ID | Given | When | Then |
|---|---|---|---|
| AC-027 | I am editing a note | I add a checklist and type one or more items | each item appears with a tickable checkbox and the checklist is saved with the note |

### US-013: Tick and untick checklist items

**Priority:** high

> As a signed-in user, I want to tick off checklist items as done and untick them, so that I can see which tasks are complete.

| ID | Given | When | Then |
|---|---|---|---|
| AC-028 | a note contains a checklist item that is unticked | I tick its checkbox | the item is shown as done and that state is saved and preserved when I reopen the note |
| AC-029 | a note contains a checklist item that is ticked | I untick its checkbox | the item returns to not-done and that state is saved |
| AC-030 | checklist items are simple to-dos with no due dates, reminders, or notifications at this version | I view a checklist item | no due-date, reminder, or notification option is offered on the item |

## EPIC-005: List, Tag, Filter, and Search Notes

Users see a list of their own notes, apply tag labels for organization, filter notes by tag, and find notes via full-text search. There is no folder or notebook hierarchy. Notes are visible only to their owner.

### US-014: View my list of notes

**Priority:** critical

> As a signed-in user, I want to see a list of my own notes, so that I can find and open the one I want.

| ID | Given | When | Then |
|---|---|---|---|
| AC-031 | I am signed in and have created notes | I open the app | I see a list of only my own notes, each showing enough to identify it and its last-edited time |
| AC-032 | another user has their own notes | I view my list | none of their notes appear in my list |
| AC-033 | I have no notes yet | I open the app | I see an empty state inviting me to create my first note |

### US-015: Add and remove tag labels on a note

**Priority:** high

> As a signed-in user, I want to attach tag labels to my notes, so that I can organize them without folders.

| ID | Given | When | Then |
|---|---|---|---|
| AC-034 | I am viewing or editing a note | I add one or more tags to it | the tags are saved and shown on the note |
| AC-035 | a note has a tag I no longer want | I remove that tag | the tag is removed from the note and the change is saved |

### US-016: Filter notes by tag

**Priority:** high

> As a signed-in user, I want to filter my notes to a chosen tag, so that I can see only the notes on a given topic.

| ID | Given | When | Then |
|---|---|---|---|
| AC-036 | I have notes with different tags | I filter by a specific tag | only my notes carrying that tag are shown |
| AC-037 | a tag filter is applied | I clear the filter | my full list of notes is shown again |

### US-017: Search notes by full text

**Priority:** high

> As a signed-in user, I want to search across the full text of my notes, so that I can find a note by words it contains.

| ID | Given | When | Then |
|---|---|---|---|
| AC-038 | I have notes containing various text | I search for a word or phrase that appears in some of them | only my notes containing that text are shown in the results |
| AC-039 | I search for text that none of my notes contain | the search completes | I see a clear no-results state |
| AC-040 | another user has notes containing my search term | I run the search | their notes never appear in my results |

## EPIC-006: Trash and Restore Deleted Notes

Deleted notes are moved to a restorable trash rather than removed immediately, so users can recover a note they deleted by mistake.

### US-018: View notes in trash

**Priority:** medium

> As a signed-in user, I want to see the notes I have deleted, so that I can recover one if I deleted it by mistake.

| ID | Given | When | Then |
|---|---|---|---|
| AC-041 | I have deleted one or more notes | I open the trash | I see my deleted notes listed separately from my active notes |

### US-019: Restore a note from trash

**Priority:** high

> As a signed-in user, I want to restore a deleted note, so that I get back content I did not mean to lose.

| ID | Given | When | Then |
|---|---|---|---|
| AC-042 | a note is in my trash | I restore it | it returns to my active list of notes with its content, formatting, and tags intact |

### US-020: Permanently delete a note from trash

**Priority:** low

> As a signed-in user, I want to permanently remove a note from trash, so that notes I am sure about are gone for good.

| ID | Given | When | Then |
|---|---|---|---|
| AC-043 | a note is in my trash | I choose to permanently delete it and confirm | the note is removed and no longer appears in trash or my active list |

## EPIC-007: Responsive Web App, Free Access, and Privacy

The product is delivered as a responsive web app usable on desktop and mobile browsers, with no native iOS/Android app. It is free to use with no payment, billing, or subscription features. Each user's notes are private to them. This epic surfaces the platform, pricing, and privacy assumptions.

### US-021: Use the app across desktop and mobile browsers

**Priority:** high

> As a user, I want the app to work and adapt on both desktop and mobile browsers, so that I can use my notes on whatever device I have.

| ID | Given | When | Then |
|---|---|---|---|
| AC-044 | I open the app in a desktop browser | the page loads | the layout fits the larger screen and all note features are usable |
| AC-045 | I open the app in a mobile browser | the page loads | the layout adapts to the small screen and all note features remain usable |
| AC-046 | there is no native iOS or Android app at this version | I want to use the product | I access it entirely through a web browser |

### US-022: Use the app free of charge

**Priority:** medium

> As a user, I want to use the app without any payment, so that I can keep notes without cost.

| ID | Given | When | Then |
|---|---|---|---|
| AC-047 | the product is free with no payment, billing, or subscription features at this version | I register and use any feature | I am never asked for payment details and no paywall or subscription prompt appears |

### US-023: Keep each user's notes private

**Priority:** critical

> As a user, I want my notes to be visible only to me, so that my private writing stays private with no sharing or collaboration.

| ID | Given | When | Then |
|---|---|---|---|
| AC-048 | I am signed in | I view, search, or filter my notes | I only ever see notes belonging to my own account |
| AC-049 | there is no sharing or collaboration at this version | I view a note | no option to share a note or invite another user is offered |
<!-- sdlc:auto:end epics -->
