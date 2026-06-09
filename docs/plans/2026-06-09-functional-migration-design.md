## Goal

Keep the current landing page design and copy intact while migrating the non-visual functionality from the reference repository.

## Scope

- Preserve the current `src/app/page.tsx` layout structure and visible design.
- Add contact normalization and validation shared by client and server.
- Upgrade registration writes to include `submissionKey`, `createdAt`, `variant`, and Apps Script action metadata.
- Add survey persistence support through a new server route and a Google Apps Script template.
- Add Amplitude default event properties for landing variant tracking.
- Restore in-progress registration and survey state from `localStorage`.

## Approach

1. Add shared utilities in `src/lib` for contact normalization and experiment variant labeling.
2. Expand the existing registration route and add a survey route, both using App Router Route Handlers.
3. Integrate the functional state machine into `src/app/page.tsx` while preserving existing markup and copy wherever possible.
4. Add only the CSS needed for hidden modal and status/error states without changing the current page styling.
5. Document required environment variables and Apps Script setup through local project files.

## Non-Goals

- No redesign of sections, typography, spacing, or copy in the existing landing page.
- No replacement of the current Google Apps Script transport with another backend.
- No change to the current top-level page information architecture.

## Verification

- `npm run build` must pass.
- Registration route must accept normalized phone or valid email input.
- Survey route must compile and accept survey payloads.
- Existing landing page sections must render with the current design unchanged.
