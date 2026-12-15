# Experience baseline

Failure prompts for the **Experience axis**: what a person hits when they see or operate the change. Terms are web; map them to the repo's platform and stack.

## Axis procedure

1. List every changed user-facing unit. That list is the coverage sweep; give each a verdict.
2. Walk each unit as a person would: keyboard only, assistive technology, narrow screen or zoom, slow or failed data.
3. The repo's design system wins: its accessible primitive is the fix. A hand-rolled replacement for one it already has is an Experience finding only when it loses accessible behaviour; otherwise it's a Standards convention violation.
4. What the code shows is `verified`. What depends on rendering is `probable` (contrast, layout at a width, focus behaviour, announcement order): name the confirming check - keyboard pass, axe/Lighthouse, screen reader, screenshot at a width, contrast from the tokens. Use an automated result if the validation state has one; don't assume the pass can run it.
5. UI security (injection, unsafe HTML, data exposure) belongs to Risk.

## A - Accessibility - can everyone operate it?

DOM order is reading order.

- **Non-semantic control** - clickable `div`/`span`, link as button or the reverse, heading level picked for size.
- **Missing accessible name** - icon-only button, unlabelled input, informative image without alt, decorative image not hidden. A placeholder is not a label.
- **Keyboard dead end** - unreachable or unusable by keyboard, positive `tabindex`, hover-only reveal, drag-only action.
- **Lost focus** - modal, menu or route change doesn't move, contain and return focus; focus outline removed.
- **Color-only meaning or weak contrast** - below WCAG AA (4.5:1 text, 3:1 large text and UI).
- **Silent update** - toast, validation error or async result not announced; error not tied to its field.
- **ARIA misuse** - `aria-hidden` on something focusable, a role contradicting the element, `aria-label` overriding visible text, state attributes never updated.
- **Motion without opt-out** - ignores `prefers-reduced-motion`.

## B - Journey - is every state handled?

- **Missing state** - loading, empty, error, success, disabled or offline not rendered for the new data path, or with no way to recover.
- **Dead-end error** - no cause or next step; a form that wipes input on error.
- **Unguarded destructive action** - delete, overwrite or send with no confirmation or undo.
- **Layout breakage** - fixed widths, clipped text, overflow at narrow width or 200% zoom, touch targets under 24 CSS px unless spaced (WCAG 2.2 AA).
- **Unstructured screen** - no title, landmarks or heading outline; "click here" links.
- **Layout shift** - late content with no reserved space.
- **Hardcoded copy** - strings, dates or numbers bypassing the repo's i18n or formatting layer. Skip when it has none.
