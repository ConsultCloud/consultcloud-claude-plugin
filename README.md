# ConsultCloud

ConsultCloud is the commercial system for consultancies. This connector lets you work on your ConsultCloud workspace from Claude: price and staff client engagements from your firm's own rate card and people, draft briefs, proposals and statements of work (SoWs) in your firm's templates, and keep every change inside the approvals your admins set.

Built in the UK by Consultcloud Ltd (company number 12428227). Website: https://consultcloud.co

## AI models used by this connector

Some ConsultCloud tools pass your request to another AI model, which writes the answer.

- **Drafting (Anthropic's Claude):** when you ask ConsultCloud to generate or regenerate a brief, proposal or SoW (the `generate_document` and `regenerate_section` tools), ConsultCloud's servers send the relevant workspace content to **Claude Sonnet 4.5, run by Anthropic**, which writes the draft. The draft is saved in your workspace for you to review.
- **Matching (OpenAI embeddings):** to suggest relevant case studies, library content and people, ConsultCloud compares text using **OpenAI's text-embedding-3-small model, run by OpenAI** and reached through Lovable's AI gateway. This model compares text; it does not write answers.

All other tools read or update your workspace directly and do not call another AI model. Prices, totals and margins are always calculated by ConsultCloud, never taken from model output.

Your content is sent only to complete the request you made, and is not used by ConsultCloud to train models. See our AI policy: https://consultcloud.co/ai-policy

## What you can do

- **Pipeline and engagements:** list projects and clients, see the pipeline, read an engagement's scope, people, commercials, risks and history.
- **Drafting:** check a brief or proposal is ready to generate, generate it, regenerate a section, edit sections and resolve open flags.
- **Pricing and team:** see the rate card and who is available, set roles and days, update commercials, and write the commercial section of a document from the calculated figures.
- **Library and know-how:** search templates, case studies and references, and propose library changes for an admin to approve.
- **Collaboration:** read and add comments, and move a project from Brief to Proposal or from Proposal to SoW.

## Control and safety

- **Admins decide what Claude can do.** Each area (workspace, library, commercial, people, admin) is switched on separately in Admin > Integrations, and is off by default. Claude acts with the same permissions as the signed-in person.
- **Preview before saving.** Rate card and library changes are shown as a preview and saved only after a person confirms.
- **Some actions stay with people.** The connector cannot delete records, send documents for signature, mark them signed, or bill anyone. Documents in Signing or Signed are locked.

## Getting started

1. You need a ConsultCloud workspace. Start a 14-day free trial at https://consultcloud.co/pricing
2. Add the ConsultCloud connector in Claude and sign in with your ConsultCloud account.
3. Ask a workspace admin to switch on the areas Claude may use, in Admin > Integrations.

## Support, privacy and security

- Support: https://consultcloud.co (support form on every page)
- Privacy policy: https://consultcloud.co/privacy
- Terms: https://consultcloud.co/terms
- Security: https://consultcloud.co/security
