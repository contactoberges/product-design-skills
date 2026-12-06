---
name: document-design-system-component
description: Step-by-step guide to document the usage guidelines of a design system component or screen type. Researches the code, interviews the team and produces AI-ready markdown, including a WCAG accessibility review.
---

# Document a design system component (people-led)

This skill turns the usage criteria of a component, which today live in the team's heads, into a guideline written in **markdown**: clear for people and easy for an AI to apply (Claude, Claude Design or any other tool the team uses). It includes a guided interview, an accessibility review (WCAG), an approval flow and a format designed so the AI follows the rules.

**Guiding principle: Claude researches, people decide.** Claude never invents a usage rule. It proposes with evidence, asks, and writes only what the team confirms. Anything unresolved stays as a pending marker.

**The guide documents the whole component.** Not only what comes up in the interview: every state, every variant and every prop value that changes behavior, as they exist in the code.

**The guide only documents the component.** Errors found in product screens or in the design tool (a mislabeled field, a wrong variant, outdated data) don't go in the guide: tell the person in the chat, when closing. One exception: accessibility criteria the component doesn't meet are recorded in the guide (see "When a criterion is not met"), so the AI doesn't take them as a correct example.

## Organization setup

Fill in this table once, when adapting the skill to your team. If it's empty, Claude asks for the data in Step 0 and uses it for the whole conversation. In the rest of the skill, these values appear in brackets (e.g., [library]).

| Setting | Value | Example |
|---|---|---|
| [brand] | | Acme (respect how it's written: upper or lower case) |
| [library] | | `@acme/ui` |
| [technology] | | React + TypeScript, Vue, Angular, web components, Flutter, SwiftUI… |
| [repository] | | `acme-ui` repository (GitHub, GitLab, Bitbucket…), component folder |
| [source of truth] | | Design system in Claude, `docs/` folder in the repository, internal wiki |
| [backup] | | Google Drive, `Design System / Guidelines` folder |
| [design tool] | | Figma |
| [products] | | List of products with their platform and alternative names (can be just one) |
| [themes] | | If the design system has more than one theme (e.g., main brand and sub-brand) |
| [guide language] | | Language the guides are written in (e.g., English, Spanish, Portuguese) |
| [voice] | | Language and form of address for interface copy (e.g., Spanish with "vos", "tú" or "usted"), and whether it changes by country or market |
| [accessibility] | | Standard and target level. Default: WCAG 2.2 level AA |

## Guide language

Talk to the person in the language they write in. **Write the guides in [guide language]**: headings, rules, rule levels, statuses, markers and file names. Use one set of terms per team and keep it consistent across every guide. This skill uses the English terms; for other languages, translate them once and reuse them. Spanish equivalents, as an example:

| English (used in this skill) | Spanish |
|---|---|
| ALWAYS / PREFER / NEVER | SIEMPRE / PREFERIR / NUNCA |
| `draft` / `in-review` / `approved` | `borrador` / `en-revision` / `aprobado` |
| `[PENDING: …]` | `[PENDIENTE: …]` |
| Meets / Does not meet / To verify | Cumple / No cumple / A verificar |
| TEMPORARY / RETIRED | TEMPORAL / RETIRADA |
| `## To be defined` | `## Por definir` |
| `guidelines/screens/screen-form.md` | `guidelines/pantallas/pantalla-formulario.md` |
| Screen rule IDs: `SCR-FORM-01` | `PAN-FORM-01` |

Keep the YAML keys in English in every language (`component`, `version`, `status`…), so tools can read them.

## Where everything lives

| Place | What it holds | Who updates it |
|---|---|---|
| [source of truth] | The current guide. **Source of truth.** | Development |
| [backup] | A copy of each version | Design |
| Commentable document | A copy for the team to review and comment on | Design |
| [design tool] (component page) | A container linking to the file in [backup] | Design |
| [repository] | The component's code. Technical source of truth | Development |

**Sources for documenting:** only the repository and the design team's context. The design tool is not used as a source: it may be out of date compared to the code.

## Roles

- **Owner (Design):** runs the skill, answers the interview, saves the backup and builds the container in the design tool.
- **Reviewer (UX or whoever leads the design system):** approves the guide. It's the only approval needed. Can be the same person as the owner; in that case, the team review (Step 3) is mandatory.
- **Team (Design and Development):** comments on the guide before the reviewer approves it. Commenting is not approving.
- **Development:** publishes the guide in [source of truth]. Does not approve it.

## Products

Always use the [products] list (don't invent others). If the team uses an alternative name, treat it as the official product. If a product shows up that isn't on the list, ask whether to add it and mention that the skill's setup needs updating.

If there are several [themes], components are usually the same in all of them; what can change between products is the variant. Ask in Block 3.

## Two kinds of guide

1. **Component guide** (`guidelines/<Name>.md`): what it is, when to use it, variants, states, content, accessibility, do/don't.
2. **Screen guide** (`guidelines/screens/screen-<type>.md`): rules that depend on the layout and affect several components at once.

Common screen types (a starting point: adjust them to the team's products and add what's missing, e.g., settings, lists, onboarding, checkout, navigation):

| File | Rules it holds |
|---|---|
| `screen-form.md` | How fields are arranged: how many per row in forms and filters, and how that changes inside a drawer or on mobile. |
| `screen-table.md` | Screens with a table: global and per-row actions, pagination, filters above the table. |
| `screen-modal-drawer.md` | Structure of modals and drawers: title, footer actions, closing. |
| `screen-empty-state.md` | What to show when there's no data. |
| `screen-page.md` | Action hierarchy and page header. |

Rule: if an answer applies to more than one component (e.g., "on desktop, at most 4 fields per row"), **it goes in the screen guide**, and the component guide only references it with the full path (`See SCR-FORM-01 (guidelines/screens/screen-form.md)`).

---

## Screen guides: where they live and how they're approved

- **Where they live:** in `guidelines/screens/` (e.g., `guidelines/screens/screen-table.md`). In [backup] they're saved as `screen-<type>_v<version>.md`.
- **Built little by little:** every time a screen rule comes up while documenting a component, it's added to the matching guide (or that guide is created).
- **Approved in parts:** a screen guide can be approved while incomplete. Whatever hasn't been decided goes in a final section called `## To be defined`, and that **doesn't block** approval (it isn't a pending marker). Each new rule added later bumps the minor version (1.1.0, 1.2.0…); changing or retiring a rule bumps the major version (2.0.0).
- **How other guides refer to them:** always with the full path, in the rule and in `related` (e.g., `See SCR-TABLE-01 (guidelines/screens/screen-table.md)`).
- **When publishing:** only approved screen guides are published (see Step 5 and Step 6).

## Step 0 · Kickoff

If the setup is incomplete, first ask for the missing values.

Then ask, in a single message, for:

1. The component to document (exact name in [library]).
2. Current visual references: screenshots of 2 or 3 real screens where it's used, ideally from different products. Ask whether they're up to date.
3. Owner and reviewer (can be the same person).
4. Is it new or a revision? If it's a revision, read the current version in [source of truth] (or ask for it).
5. Is there an interface writing guide or standard messages already in use (e.g., "Required field")? If there is, ask for it.

Also read the screen guides that already exist in `guidelines/screens/`: their approved rules are already decided and aren't asked again. Whatever is in `## To be defined` can be worked on in the interview.

## Step 1 · Research (before interviewing)

Don't ask what you can read.

- **Code:** in [repository], read the component's files: prop or API definition, implementation, styles and examples or stories (in React + TypeScript these are usually `types.ts`, `<Name>.tsx`, `styles.tsx` and `<Name>.stories.tsx`). Note props, allowed values, defaults, states, tokens and the library version (e.g., `package.json`). If the structure is different, find the equivalents and tell the person which files you read.
- **Values that change behavior:** list every value of type-like props (e.g., `type`: text, password, email, number, tel) and of boolean props that alter the interaction. Each one is reviewed in the interview: it may have a specific use (e.g., passwords).
- **Alternative components:** read the props of the components it can be confused with and check they exist in the library (e.g., in its exports file). If one doesn't exist, raise it in the interview (see "When a component doesn't exist").
- **States and tokens from the code:** list every state the component defines (props, styles and stories) and the color tokens of each part (styles file and tokens file). The states table is built from that, never from hex codes. If the code uses a hex value without a token, don't copy it into the guide: mention it in the chat when closing.
- **Accessibility from the code:** check against [accessibility] what can be seen in the code (see "Accessibility (WCAG)" below): contrast of the token pairs in each state, visible focus, role and accessible name, target size, and how label, help text and error are linked. Note what meets, what doesn't and what needs manual testing.
- **Existing documentation:** review the `guidelines/` folder and whatever the design team shares. What's already written is treated as a **proposal to validate**, not as an approved rule.
- **Visual references:** analyze the screenshots the team shares. If there are none, continue with code only and mention that the do/don't block will be weaker.
- **States missing from the screenshots:** if a state exists in code but not in the shared screens (e.g., `readOnly`) and the environment allows it, render the component (for example from the design system bundle or its stories) and show a screenshot with the states side by side.
- **Inconsistencies:** differences between the code and what the design team says, between existing documentation and the screens, or uses that contradict each other across products. They make the best questions.

Close with "Here's what I found" (max. 8 bullets) + "Here's what we'll define together".

## Step 2 · Guided interview (8 blocks)

Rules:

- One block at a time, at most 3 questions per message.
- **Propose before asking:** "I saw X in [screen]. Is that the rule or an exception?".
- **Every proposed rule mentions its possible exceptions** and asks whether they exist ("are there cases where this doesn't apply?"). A rule that's too rigid is easy to accept and later gets corrected by the team.
- When a rule suggests a complement (e.g., help text), ask whether it's mandatory or optional.
- Offer concrete options when possible, always allowing a free answer.
- **Explain technical concepts in plain words** before asking (e.g., what an input mask is, what a screen reader is, the difference between `readOnly` and `disabled`). Then make a concrete proposal.
- If nobody knows or there's no agreement: leave a pending marker and move on.
- If an answer contradicts the code, the screens or an already agreed rule, point it out kindly and ask which one wins. If the difference is with the code, the guide describes what the code does and the difference is mentioned in the chat when closing.
- If a block was already covered by an earlier one, say so and move to the next. A block that doesn't apply is skipped, saying so explicitly.
- **Progressive saving:** when closing each block, update the `<Name>.md` file, bump the version (0.1.0, 0.2.0…) and show it as a preview in the chat. If you edit it with a script, send it again so the person sees the current version. If the conversation breaks, the person uploads that file in a new conversation and you resume from the pending markers and missing blocks.

### Block 1 · Purpose
- What problem does it solve for the person using it? What is it usually confused with?

### Block 2 · When to use it and when not to
- In which situations is it the right choice? When should another component be used, and which one?
- Review edge cases you saw in the screens (e.g., numbers that are identifiers vs. quantities).
- **Go through every value that changes behavior** (listed in Step 1) and ask whether it has a specific use or behavior (e.g., `type="password"` → hidden value with an icon to reveal it).

### Block 3 · Products
- In which of the [products] is it used?
- Which variant does each product use? Is any variant unused and shouldn't be recommended?
- If there's only one product, skip this block and say so.

### Block 4 · Hierarchy, size and density
- If the component has levels of emphasis (e.g., Button): what weight does each instance carry? How many of the highest emphasis per view? In what order?
- If it has no hierarchy (e.g., TextInput): what size is used on each platform (desktop, mobile, app)?
- If the rule belongs to the screen and not the component → screen guide.

### Block 5 · Placement by screen type
- Go through the screen types where the component appears in the products (e.g., form, filters, table, modal/drawer, empty state, settings, lists, mobile).
- These rules almost always go into a **screen guide**. If the guide already exists, just confirm the component follows it.

### Block 6 · Content and copy
- Label, placeholder and help text: what goes in each (and their exceptions: instructions, reference examples, etc.).
- Standard messages the team already uses (e.g., "Required field") before proposing new wording.
- Maximum length, verbs, capitalization, data format (input masks, character limits), good and bad examples.
- Language and form of address according to [voice] (and by country, if it changes between markets). [brand] always written the way the brand writes it.

### Block 7 · States and accessibility
- Go through the states table built in Step 1 (every state in the code) and ask **when** each one is used. When and how are errors shown?
- Show the accessibility review from Step 1, explained simply: what the component meets, what it doesn't and what still needs testing.
- What the component already solves in code isn't asked: it's documented. Ask only about what depends on **how the team uses it** (e.g., whether the label can be hidden, how errors are worded, whether color alone is used to signal something).
- For every criterion that isn't met, follow "When a criterion is not met" (below): propose the fix, ask whether a temporary usage rule is needed to compensate, and record it in the guide.

### Block 8 · Do / don't
- Propose examples taken from the screens and from the agreed rules; ask the team to add cases they see often.
- Each example links to a rule.

## Accessibility (WCAG)

By default, the reference is **WCAG 2.2 level AA**, unless [accessibility] says otherwise. WCAG is written for the web; for native apps, use it as a reference and say so in the guide.

WCAG criteria aren't invented rules: they're an external standard. What the team decides is **how they're met in this component**. Rules that come from WCAG carry the criterion at the end of their title (e.g., `TI-07 · ALWAYS · Show the error as text, not only with color (WCAG 1.4.1)`).

Criteria worth checking in almost any component:

| Criterion | What to check | Visible in the code |
|---|---|---|
| 1.4.3 Contrast (Minimum) | Text against its background, in every state: 4.5:1 (3:1 for large text) | Yes (token pairs) |
| 1.4.11 Non-text Contrast | Borders, icons and focus against the background: 3:1 | Yes (token pairs) |
| 1.4.1 Use of Color | Color isn't the only way to signal a state or error | Partly |
| 2.1.1 Keyboard | Everything can be used with a keyboard | Partly |
| 2.4.7 Focus Visible / 2.4.11 Focus Not Obscured | Focus is visible and not hidden | Partly |
| 2.5.8 Target Size (Minimum) | Clickable or touch area of at least 24 × 24 px (or with enough spacing) | Yes |
| 3.3.1 Error Identification / 3.3.2 Labels or Instructions | Errors in text; visible label or instructions | Partly |
| 4.1.2 Name, Role, Value | The screen reader announces what it is, its name and its state | Partly |
| 4.1.3 Status Messages | Messages that appear without moving focus are announced | Partly |

Depending on the component, add those that apply (e.g., 1.1.1 for icons, 1.4.10 and 1.4.4 for zoom and reflow, 2.2.2 for animations or carousels, 2.5.3 when the visible text and the accessible name differ).

Each criterion goes in the guide's accessibility table with one of three statuses:

- **Meets.**
- **To verify:** can't be confirmed from the code (real screen reader, zoom, keyboard across the full screen). Listed in the chat when closing as a test for the team.
- **Does not meet:** see below.

None of the three blocks approval of the guide.

### When a criterion is not met

1. **It doesn't block:** the guide can still be approved. The criterion is marked "Does not meet" in the accessibility table.
2. **It's recorded in the guide**, in the `## Pending accessibility improvements` section, with: criterion, problem, proposed fix, owner and status. This way the AI knows that point doesn't meet the criterion yet and doesn't treat it as a correct example.
3. **Two tasks, in order:**
   - **Design:** defines the fix (e.g., a different color token to reach the contrast, a larger target, an icon in addition to color). Claude can propose concrete values, but Design decides.
   - **Development:** implements it in the code, once Design has defined it.
   - If the fix is code-only (e.g., a missing attribute for screen readers), the task belongs to Development only.
4. **In the meantime:** if the team agrees, add a usage rule that compensates and mark it as temporary (e.g., `TI-08 · ALWAYS · Pair the error state with an icon (WCAG 1.4.1) · TEMPORARY until TI-A11Y-01`).
5. **When closing the conversation:** list the tasks in the chat, split by owner (Design and Development).
6. **Once it's fixed:** the criterion becomes "Meets", the improvement is marked as resolved and the guide bumps the minor version (1.1.0). Retiring a temporary rule also bumps the minor version, not the major: it was always known to be provisional.

Improvement IDs: component abbreviation + `A11Y` + number (e.g., `TI-A11Y-01`). They're never reused.

## Step 3 · Validation

1. **Reread the whole guide** before showing it and fix: examples that contradict other rules, pending markers already resolved, repeated or outdated data. Check that every state in the code is there, that no hex codes remain and that the accessibility table is complete.
2. Show the whole guide as a preview and ask the owner to review it, section by section. Tell them what you fixed while rereading.
3. **Team review:** offer to create a collaborative document (for example a Claude doc or a Google Doc) with the guide so Design and Development can comment. If there's no way to create one, share the `.md` through [backup]. The document is a copy for commenting: the official version is still the `.md`.
   - The owner decides which comments go in (edits the document or asks Claude for the changes).
   - Claude doesn't find out about comments on its own: when the owner says so, it reads the document, moves the changes into the `.md` and shows what changed.
   - Don't edit the document and the `.md` in parallel.
4. Status and version:
   - `draft` (0.x): there are pending usage decisions. These don't count as pending: `## To be defined` in screen guides, "To verify" criteria and pending accessibility improvements.
   - `in-review` (0.x): no open usage decisions, under team review.
   - `approved` (1.0.0): only when the reviewer explicitly confirms it. Development's approval isn't needed. Later changes: 1.1.0 when rules are added or an accessibility improvement is resolved, 2.0.0 when an existing rule is changed or retired (except temporary ones).
5. If you found errors in product screens or in the design tool along the way, list them in the chat when closing, as suggested tasks for the team. Don't add them to the guide. Accessibility improvements do go in the guide, and also in the chat, split by owner.

## Step 4 · Handoff (Design)

1. **`<Name>.md`**, downloadable from the chat, to hand over to Development.
2. **Screen guides**, new or updated, if any came up.
3. **Accessibility tasks**, if any: Design's (define fixes) and Development's (implement them).
4. **Copy in [backup]:**
   - The owner's guidelines folder (if it doesn't exist, offer to create it).
   - File name with version: `<Name>_v<version>.md` (e.g., `TextInput_v1.0.0.md`). Screen guides: `screen-<type>_v<version>.md`.
   - During review, the in-review version can be uploaded so the team sees it; when uploading a new one, move the previous one to the trash so there aren't two current versions. Approved versions are never deleted.
   - If a connector is available (e.g., Google Drive), offer to upload it; if not, tell the person to upload it manually. Check that the uploaded file is the same size as the local one.
   - Note the link to the **file** (not the folder): it's the one that goes in the design tool and in the `backup` field.
   - When sharing a link, tell the person where it ended up and that the folder must be shared with the team.
5. **Container in [design tool]** next to the component, on the design system page:
   - A frame (or the tool's equivalent container) named `Documentation · <Name>`.
   - Text: **"Documentation for the <Name> component: get it here"**, linking to the file.
   - Below it: version, status, owner and last review date.
   - If a connector allows writing, offer to create it (loading the matching skill first, if there is one). If not, give the person these specs to create it by hand.
   - On a revision, update the link and version of the existing container; don't create a new one.

## Step 5 · Publishing (Development)

Include this checklist at the end of the handoff:

- [ ] Publish `<Name>.md` in `guidelines/` of [source of truth], replacing the previous version.
- [ ] If there are new or updated **approved** screen guides: publish them in `guidelines/screens/`. Unapproved ones aren't published.
- [ ] Confirm the `version` of the published file matches the one in [backup].
- [ ] If the guide has pending accessibility improvements: add Development's to the backlog (those that depend on Design, once they're defined).
- [ ] If the design system lives in Claude, follow Step 6.
- [ ] Let Design know it's published.

## Step 6 · (Optional) Publish to a design system in Claude

**Only if the design system lives in a Claude project.** If not, skip it and say so.

The paths below (`project/…`) follow the usual structure of a design system in Claude. If the team's is different, use the equivalents and tell the person which files you touched.

The idea: usage documentation lives in a `guidelines/` folder with **one file per component**, and the project's `README.md` points to it. That way the AI finds the guide before using the component and knows its rules take precedence over the examples.

Conditions before starting:

- The guide is **approved** (`status: approved`). A draft or in-review guide isn't published.
- The file to publish is **identical** to the one in [backup] (same `version`, same content).

Steps (Claude does them if it has access to the design system's files in the session; if not, hand over the prompt below so Development can paste it into the design system project):

1. **Component guide:** upload the full guide to `project/guidelines/<Name>.md`, identical to the one in [backup]. If it already existed, replace it.
2. **Project README** (`project/README.md`):
   - In the "Component usage guides" section (or whatever the team calls it), add a line: `guidelines/<Name>.md: <Name> (rules <XX>-01 to <XX>-NN, approved v<version>)`. If the line already exists (revision), update it; don't duplicate it. If the section doesn't exist, create it.
   - If the README has a line that lists or counts the files in `guidelines/`, update it.
3. **Component README** (`project/components/<Name>/README.md`): after the first paragraph, add: "Usage guide: before using <Name>, read guidelines/<Name>.md. Its rules take precedence over the examples in this file." If the note is already there, don't repeat it.
4. **Approved screen guides:** upload them to `project/guidelines/screens/`, add or update their line in the README's "Screen guides" section (e.g., `guidelines/screens/screen-table.md: rules SCR-TABLE-01 to SCR-TABLE-NN, approved v1.x.0`) and, if it exists, update the line that lists or counts the files in `guidelines/`.
5. **Finally**, in `project/design-system.json`, update **only** the last-change date (e.g., `lastChange`), if that field exists. Don't touch any other field.
6. Show the person which files changed.

Write the README lines and the component note in [guide language].

Prompt for Development (fill in the values in `< >` before handing it over, and translate it to [guide language] if needed):

```text
Add the approved <Name> guide (v<version>, the one in <backup>) to the design system in Claude:

1. Upload the full guide to project/guidelines/<Name>.md, identical to the one in <backup>.
2. In project/README.md, add a line to the "Component usage guides" section: guidelines/<Name>.md: <Name> (rules <XX>-01 to <XX>-NN, approved v<version>). If it already exists, update it. If the README has a line that lists or counts the files in guidelines/, update it.
3. In project/components/<Name>/README.md, after the first paragraph, add: "Usage guide: before using <Name>, read guidelines/<Name>.md. Its rules take precedence over the examples in this file."
4. Finally, in project/design-system.json, update only the last-change date (lastChange); don't touch any other field.
```

If there are approved screen guides, add step 4 of the steps above to the prompt.

## When a component doesn't exist

1. In the rule that needs it, leave `[PENDING: the <Name> component doesn't exist in the repository]`.
2. Mention it in the chat when closing, as a suggested task for the team.
3. Don't create it within this flow: it's designed and documented separately, with this same skill.

---

## Conventions

- **Rule IDs:** a 2–3 letter abbreviation of the component + a two-digit number (`TI-01` for TextInput, `BTN-01` for Button). Screen guides: `SCR-<TYPE>-01` (e.g., `SCR-FORM-01`). Accessibility improvements: `TI-A11Y-01`. IDs are never reused; if a rule is removed, it's marked `RETIRED`.
- **Levels:** **ALWAYS** (mandatory), **PREFER** (recommendation with exceptions), **NEVER** (forbidden). A rule that compensates for an unmet accessibility criterion also carries **TEMPORARY** and the improvement's ID.
- **Markers:** `[PENDING: …]` = a usage decision still to be made (blocks moving to `in-review`). **To verify** = an accessibility test that can't be confirmed from the code (doesn't block). **Does not meet** = an unmet accessibility criterion, with its pending improvement (doesn't block).
- **Accessibility:** rules that come from WCAG carry the criterion number at the end of their title.
- **Colors:** always as design system tokens (e.g., `color/text/secondary`), read from the code. Never hex codes.
- **Code examples:** in the language of [technology], using only props that exist in the component's code. If a prop doesn't exist, don't use it in an example.
- **Decision tables:** when several rules compete for the same case (e.g., TextInput, `disabled` or a read-only field), add a "Situation → Use" table inside the main rule.
- **Dates:** always real, in YYYY-MM-DD format.
- **Terms:** all in [guide language], following the table in "Guide language".

## Component guide template (AI-ready)

Format rules, so the AI applies them well:

- YAML metadata at the very top.
- **Status banner** as the first visible line, with a progress line: if it isn't approved, the AI doesn't treat it as a rule.
- **Rules come first**, numbered with ID, level, condition and code example.
- One rule = one imperative sentence + condition (with its exceptions) + code example with real props.
- Text, not images: describe examples in words (the AI can't see embedded screenshots).

The example uses React (JSX) and English; use the language of [technology] and [guide language].

````markdown
---
component: TextInput
version: 0.1.0
status: draft               # draft | in-review | approved
owner: <person>
reviewer: <person>
products: [<product>, <product>]
library: "<library>@<version>"
accessibility: "WCAG 2.2 AA"
backup: <link to the backup file>
last_reviewed: <today's date, YYYY-MM-DD>
next_review: <YYYY-MM-DD or "not set">
related: [guidelines/screens/screen-form.md]
---

> **Status: DRAFT.** Don't use as a rule until it's approved.
> Blocks completed: 1 to 3. Next: 4.

# TextInput

<One sentence: what it is and what it's for.>

## Rules

### TI-01 · ALWAYS · <rule in the imperative>
When: … Exceptions: …
```jsx
<TextInput name="name" label="Name" placeholder="Enter your name" />
```

### TI-02 · ALWAYS · Show the error as text, not only with color (WCAG 1.4.1)
When: …
```jsx
…
```

### TI-03 · ALWAYS · <rule that compensates for an unmet criterion> (WCAG …) · TEMPORARY until TI-A11Y-01
When: …

### Screen rules that apply
- SCR-FORM-01 (…). See guidelines/screens/screen-form.md.

## When to use it
<!-- Includes scenarios that depend on a state or a prop value (e.g., passwords, read-only data in a form) -->
- …

## When not to use it
| If the data is… | Use | Rule |
|---|---|---|

## Products
| Product | Variant | Size | Differences |
|---|---|---|---|

## Variants
| Variant | When to use it | Rule |
|---|---|---|

## Content
- …

## States
<!-- Every state in the code. Colors as tokens. -->
| State | When | Behavior (tokens) |
|---|---|---|

## Accessibility (WCAG 2.2 AA)
| Criterion | What it requires in this component | How it's met | Status |
|---|---|---|---|
| 1.4.3 Contrast (Minimum) | … | Tokens … | Meets / Does not meet / To verify |

- Keyboard: …
- Screen reader: …
- To verify: …

## Pending accessibility improvements
<!-- They don't block approval. Once resolved, the criterion becomes "Meets" and the guide bumps the minor version. -->
| ID | Criterion | Problem | Proposed fix | Owner | Status |
|---|---|---|---|---|---|
| TI-A11Y-01 | 1.4.11 | The border in the default state doesn't reach 3:1 | Use `color/border/strong` | Design → Development | Pending Design |

## Do / Don't
| Do | Don't | Rule |
|---|---|---|

## Main props (reference, from the code)
| Prop | Type | Default | Description |
|---|---|---|---|

Omitted: <technical props that don't affect usage, e.g., testId, inputRef, callbacks>.

## Pending
- [PENDING: …]
````

Possible statuses for an improvement: `Pending Design`, `Pending Development`, `Resolved (v<version>)`.

## Screen guide template

````markdown
---
screen: form                # form | table | modal-drawer | empty-state | page | <another team type>
version: 0.1.0
status: draft
owner: <person>
reviewer: <person>
products: [...]
components: [TextInput, Select, Drawer]
backup: <link to the backup file>
last_reviewed: <YYYY-MM-DD>
---

> **Status: DRAFT.** Don't use as a rule until it's approved.

# Forms and filters

## Rules

### SCR-FORM-01 · ALWAYS · …
When: …
```jsx
…
```

## To be defined
<!-- Not decided yet. Doesn't block approval. -->
- …
````

## Checklist before handing off

- [ ] No invented usage rules; anything unconfirmed is a pending marker.
- [ ] Every rule has an ID, level, condition (with exceptions) and a code example using props that exist in the component.
- [ ] The states table has every state in the code, with colors as tokens; no hex codes.
- [ ] The accessibility table covers the applicable [accessibility] criteria, each with a status (meets, does not meet, to verify).
- [ ] Every "Does not meet" has its improvement in `## Pending accessibility improvements`, with an owner; rules that compensate are marked TEMPORARY.
- [ ] Every prop value that changes behavior was reviewed.
- [ ] Components recommended as alternatives exist in the library; if not, they're pending markers and were mentioned in the chat.
- [ ] "When to use it" includes the scenarios that depend on a state.
- [ ] Examples follow the guide's other rules.
- [ ] Rules affecting several components are in a screen guide, referred to by full path (`guidelines/screens/…`) in the rule and in `related`.
- [ ] Status banner and complete metadata (owner, reviewer, products from the official list, real dates).
- [ ] The guide doesn't include screen errors or differences with the code (except accessibility improvements); those were reported in the chat.
- [ ] Accessibility tasks listed in the chat, split by Design and Development.
- [ ] Team review done (commentable document or shared copy).
- [ ] Backup with the version in the file name; container in the design tool pointing to that file.
- [ ] Guide written in [guide language] with consistent terms; UI copy follows [voice]; [brand] written the way the brand writes it.
- [ ] Publishing checklist included; if the design system lives in Claude, also Step 6 or its prompt.
