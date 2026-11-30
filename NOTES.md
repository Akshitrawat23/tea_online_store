# Mistvale Tea Co. — implementation notes

## What I changed
- Replaced the original neon/purple/pink styling with Mistvale's tea-green, leaf, cream, parchment and saffron design tokens and a calmer editorial layout.
- Changed typography to Playfair Display for headings and DM Sans for body copy, loaded through one Google Fonts stylesheet link.
- Removed jQuery, Font Awesome and Animate.css dependencies; removed the blinking sale treatment and unsolicited timed newsletter popup.
- Updated the hero copy to the approved tagline and removed the unsupported Shark Tank claim and invented aggregate review score/count.
- Added responsive two-column mobile product cards, visible focus states, reduced-motion handling, more descriptive image alt text, and an inline newsletter form.
- Added approved FAQ copy and Organization / FAQPage / Product structured data.
- Reworked search, category filtering and sorting to compose together; search results ignore stale asynchronous responses, and sold-out products sort last.
- Reworked cart state to tolerate empty/corrupt localStorage, use product data as the source of prices, enforce stock and five-per-product limits, calculate the coupon once, exclude Gifts from the discount, and calculate shipping after discounts.
- Reworked delivery-check validation and error handling so invalid pincodes show a message and the API promise has a completion path.
- Preserved the original `PRODUCTS` block, the `API START`–`API END` block, checkout form action/method/field names, and the approved footer legal wording.

## What AI got wrong / risks I checked
- The original code included unsupported marketing claims (Shark Tank India and an aggregate 4.9/5 score with 10,000+ customers); these were removed because the brief does not substantiate them.
- The original page had an expired Diwali countdown date and a sale claim; this was replaced with non-promotional brand copy rather than inventing a new offer.
- The product data and API are treated as immutable, despite other code being rewritten. Their exact text was compared against the supplied starter file.
- The supplied image assets are still the original placeholders and have not yet been regenerated or optimised. This remains required work before final submission.
- The newsletter currently confirms the form interaction locally; there is no newsletter backend endpoint in the task kit, so it does not claim to have actually subscribed the address.

## How I tested it
- Extracted and inspected `BRAND.md`, `README.md`, and the original `index.html`.
- Compared the `PRODUCTS` block and simulated `API` block in the modified file against the original archive; both are unchanged.
- Ran `node --check` on the inline executable JavaScript; it passed.
- Attempted a Chromium headless smoke test, but the headless browser process did not complete in this environment. A full interactive browser test, mobile-size check, keyboard walkthrough and Lighthouse run are still outstanding and must be completed before submission.

## Questions for the team
- The brand guide says the footer legal wording must remain exactly unchanged, including the legacy copyright year and spelling; I have preserved it verbatim as instructed.
- The brief mentions a free-shipping threshold but the original store uses conflicting values. I used ₹599, matching the original cart's threshold, and recorded this as a temporary assumption to confirm.
- The brief requires eight professionally generated product images, a hero banner and a clean logo. Those replacements are not completed in this version.

## Time spent
- Initial implementation and static checks: approximately 1 hour. This is an estimate for work completed so far, not the full assessment.

## Extra features
- Added a quick-view panel and a simple wishlist-heart visual interaction from the original starter. Wishlist persistence is not implemented.

## With more time I would
- Generate and optimise all required image assets, test all eight products visually, and verify responsive crops.
- Complete browser-based cart/coupon/pincode regression tests, keyboard and screen-reader checks, and Lighthouse SEO/accessibility/performance audits.
- Refine focus management for the cart drawer and quick-view dialog, and verify all dynamic status messages with assistive technology.
