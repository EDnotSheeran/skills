# Browser validation checklist

## Before opening the browser

- Confirm the development server is running and note its actual local URL.
- Confirm the target route loads without a build or runtime error.
- Identify the intended reference viewport if the user supplied a screenshot.

## Viewports

Use this default Playwright viewport matrix:

| Priority | CSS viewport | Purpose |
|---|---:|---|
| Primary desktop | **1920×1080** | Main Full HD 16:9 reference |
| Secondary desktop | 1600×900 | 16:9 at a smaller width |
| Compact desktop/laptop | 1366×768 | Smaller laptop and vertical-space check |
| Alternate desktop | 1440×900 | 16:10 supplementary check |
| Tablet | 768×1024 (or project breakpoint) | Tablet |
| Mobile | 390×844 (or project breakpoint) | Mobile |

Do not treat 1440×900 as the sole or primary desktop viewport: it is 16:10. The primary composition must be reviewed at 1920×1080, with a second 16:9 check at 1600×900.

These are browser CSS viewport dimensions, not guaranteed physical monitor resolutions. Set Playwright's viewport explicitly for repeatable screenshots. Review the initial viewport separately from full-page screenshots; the first screen must have a deliberate composition and should not require unnecessary scrolling to reveal the page's main purpose.

## Visual inspection

Review:
- Overall composition and hierarchy.
- Alignment and spacing.
- Typography scale and line wrapping.
- Content density and visual balance.
- Sidebar/header behavior.
- Card and table sizing.
- Chart readability.
- Image cropping and SVG scaling.
- Overflow, clipping, and unexpected scrollbars.
- Hover, focus, active, selected, disabled, loading, and empty states.

## Interaction inspection

Exercise relevant:
- Navigation links.
- Dropdowns and context menus.
- Tabs and segmented controls.
- Search and filters.
- Dialogs, sheets, and drawers.
- Forms and validation errors.
- Pagination and sorting.
- Toasts and simulated success/error states.

## Accessibility spot checks

- Navigate with keyboard only.
- Confirm focus is visible and follows a logical order.
- Confirm controls have accessible names.
- Confirm dialogs manage focus appropriately.
- Confirm form fields expose labels and errors.
- Confirm reduced-motion preferences are respected where motion is used.

## Final pass

Capture fresh screenshots after corrections. Compare them with the original reference or visual plan. Report actual validation performed and any remaining limitation. Do not state that Playwright passed if it was not run.
