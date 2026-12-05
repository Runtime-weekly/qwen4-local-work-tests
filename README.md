# Qwen4: useful work on one DGX Spark

[Watch the RUNTIME episode: Qwen4 on One DGX Spark — What Actually Worked](https://youtu.be/ZQUDuEBTFyc)

An evidence companion for the RUNTIME local-model episode. This package contains original prompts, fictional inputs, unmodified selected model outputs, and the exact model/runtime identity. It is a worked experiment, not a broad benchmark or a hosted assistant.

Start with MODEL.md, then PROMPTS.md and the corresponding inputs/results. The public inbox copy spells synthetic email addresses with [at] instead of @; the evaluated original is retained privately. All names and records are synthetic; `.example` links are inert placeholders. No real mailbox, payments, or private projects were used. The model received no answer keys. Python calculations ran in an isolated container with no network.

Measured results:
- Inbox first attempt: 103.99 seconds. Follow-up wording/priority revision: 141.92 seconds. Correctly merged later quote/meeting corrections, but first-pass prioritization needed editing. Fictional wording in one fixture affected the first pickup reminder, so the follow-up explicitly clarified the hypothetical scenario. The revised schedule still mixes a deadline with appointment chronology.
- Clean receipt image: 14.65 seconds to first answer text; 22.15 seconds complete. Returned the correct $13.03 total; expiry dates remained unknown. One clean image is not a general OCR benchmark.
- Grocery app first build: 537.95 seconds. Actual browser checks verified CRUD, separate purchase batches, shared server state and persistence through restart. Phone receipt layout and repeat-import behavior were improved through follow-up. Total repair-run time was 1,139.68 seconds (about 19 minutes), plus independent checking and a separate documentation-only final call. Two remaining browser issues: a receipt-level purchaser overwrites a per-item correction; receipt review on a copied old-version database can revive a previously deleted line because the old version retained no tombstone. The final code is a reviewed prototype, not a clean pass on every workflow. The app uses a saved extraction, not live photo inference.
- Invoice reconciliation: 210.58 seconds. Proposed $1,399.45 for human review, matching the independently prepared per-invoice amounts. $47.92 quantity dispute, $16.00 price discrepancy, one $50.00 credit, one duplicate excluded, and an unmatched $900 invoice held. No payments executed.
- Three short nonthinking text probes: about 28.2–28.4 decode tokens/second baseline; 34.5–37.4 with built-in MTP. Different answer lengths; narrow observations rather than a controlled general benchmark.
- MTP runtime startup: 321.25 seconds, separate from warm task times.

The first attempts remain available alongside the revisions. Two context-budget rejections originated in our harness, and one early continuation ended with a native tool-parser stream error before any tool was dispatched. We preserved these and continued from saved files. Repair runs gained an exact-file-edit tool and a fresh context; they are not a controlled comparison with the initial build. Correct results here do not establish broad phishing resistance, secure app deployment, maximum context support, or parity with other models. This package contains selected results, not private infrastructure logs or voice assets.

This is an evidence collection, not a complete runnable benchmark: the original receipt image, grocery application and execution harness are not included. The published inbox and invoice fixtures can be used with the prompts to inspect or repeat those tasks in your own isolated environment. Runtime settings are recorded in MODEL.md; follow the linked official deployment recipe for installation. No tools need access to a real inbox or payment system.

Original documentation, prompts and synthetic fixtures in this collection are available under the MIT license. Model-generated outputs are retained as experiment results. Upstream model weights and software keep their respective licenses and are not redistributed here.
