---
name: luthor-marketing-review
description: Run a marketing compliance pre-review in Luthor for RIA, wealth management or financial advisor content (blog posts, social posts, emails, advisor bios, web pages), then fix and resubmit the copy, compare versions, find sources for claims, suggest disclosures, or request human compliance review. Use when the user asks to check, review, pre-clear, fix or substantiate marketing copy for SEC Marketing Rule, FINRA or firm policy issues using Luthor, or asks about an existing Luthor review.
---

# Luthor marketing compliance pre-review

Luthor reviews marketing content against regulatory rules (SEC Marketing Rule, FINRA communications rules) and the firm's own policies, then reports findings that a human compliance reviewer can act on. These tools come from the Luthor MCP server.

Luthor's AI output is a **pre-review**. It is never final compliance approval. Say so when you report results, and never describe content as "approved" or "compliant" because Luthor returned few or no findings.

## Workflow

1. **Find or pick the review.** When the user refers to an existing review ("my last review", "the Q3 webinar email", "REV-1042") and you do not already have its id, call `list_reviews`. Pass `search` with words from the title or the review number, `owner: "mine"` when the user means their own reviews, and `stage` (`drafting`, `needs_review`, `needs_revisions`, `approved`, `withdrawn` or `stale`) when they narrow it down. Results are most recently updated first. If several reviews match, show their titles and dates and ask which one. Skip to step 4 once you have the id.
2. **Pick the workspace.** Read the `luthor://workspaces` resource. If the account has several workspaces (clients), ask which one the content belongs to. If there is only one, use it without asking. Pass its `workspace_id` to `submit_marketing_review`, `review_url` and `suggest_disclosures`; without it, a new review is not assigned to any workspace. Tools that work on an existing review take its `review_id` instead.
3. **Submit new content.**
   - Text the user pasted or wrote: call `submit_marketing_review` with `content` and the best-fitting `asset_type` (`blog_post`, `email`, `social_post`, `website_page`, `advisor_bio`, `newsletter`, or another value the tool schema lists). Add `channel`, `audience` and `title` when the user gave them.
   - A published page: call `review_url` with the `url`.
   - Both return a review id. Keep it for the rest of the conversation.
4. **Wait for analysis.** Call `get_review_status` with the review id. Analysis usually takes one to three minutes. While the status is still processing, tell the user it is running and check again rather than guessing at results.
5. **Report findings.** Call `list_open_findings`. Group findings by severity, quote the flagged text, and explain each issue in plain language with the policy context Luthor returns. Each finding's `suggested_revisions` lists every fix Luthor proposed, with an explanation; offer the alternatives when there is more than one. Do not invent findings Luthor did not report.
6. **Help fix the copy.**
   - For a copywriter-ready summary, call `create_revision_brief`.
   - When findings mention missing or weak disclosures, call `suggest_disclosures` with the draft text. Use the workspace's approved disclosure language exactly as returned; do not paraphrase approved disclosures.
   - If the user wants a rewritten draft, rewrite only the flagged passages and keep approved disclosure text verbatim.
7. **Substantiate claims.** For a `claim_verification` finding, the user can ask Luthor to look for supporting sources. Call `fact_check_claim` with the review id and the finding's `finding_id`. It searches the firm's reference documents and the public web, which sends the claim text to a search provider, so run it only when the user asks for sources. The search runs in the background: while the returned `status` is `searching`, tell the user it is running and call `fact_check_claim` again (without `refresh`) after a short wait rather than guessing. Present the citations with their titles, links and the suggested footnote, and say that a human reviewer decides whether a source substantiates the claim. Earlier results are returned unless you pass `refresh: true`; once a reviewer has selected a source, that source is returned instead of a new search.
8. **Resubmit and compare.** When the user accepts the revised draft, confirm they want it uploaded to the same review, then call `submit_revision` with the review id and the full revised text (not only the changed passages). Add a short `note` describing what changed. Wait for analysis as in step 4, then call `compare_revisions` to show which earlier findings the new version resolved, which are still open, and which findings are new. Repeat steps 6 to 8 until the user is satisfied. Use `submit_marketing_review` instead only when the user wants a separate review.
9. **Route to people.** Only when the user explicitly asks to send the content to their compliance team, call `request_human_review` with `confirm_user_intent: true`. Only when the user explicitly asks for an audit record, call `export_audit_packet` with `confirm_user_intent: true`. Both actions are recorded in the firm's audit log and cannot be undone from here, so confirm the review id and intent with the user first.

## Context resources

- `luthor://workspaces/{id}/policies`: the firm's review policies and rulesets.
- `luthor://workspaces/{id}/disclosures` and `.../approved-language`: approved disclosure text.
- `luthor://rules/sec-marketing-rule`: a summary of the SEC Marketing Rule.

Read these when the user asks why something was flagged or which language is approved.

## When not to use Luthor

- Questions that are not about reviewing marketing or communications content.
- Requests for legal advice or a final approval decision; explain that a human compliance reviewer makes that call.
- Content the user has not asked to send to Luthor. Submitting creates a review record in their firm's account.

## Errors

- `forbidden` or a missing-scope message: the connection lacks that permission. Tell the user an account admin can reconnect Luthor with broader access, or that their role does not allow the action.
- `not_found`: the review or workspace is outside what this connection can see.
- `review_locked`: the review is approved or archived, so its claims can no longer change. Fact-check results that already exist are still returned.
- Quota or rate-limit messages: report them and stop submitting; do not retry in a loop.
