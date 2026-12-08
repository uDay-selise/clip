# Plan 4 · change home page

The hello page now adds three short points under the headline: what Donkey sells, that prices are in pounds, and that Sign up is the way into the shop. The Sign up button sits under them and still leads into the shop.

**What this plan does**
- Changes PG-01 See the home page

**Built with (Blocks)**: what the plan says each feature uses and why. `.studio/blocks-usage.md` starts from these lines: keep each, and add what a feature needs that they miss.
- PG-01 See the home page
  - public records: Shows the home page wording the team keeps, so shoppers read it without signing in.

**Build steps**
- [ ] **T07 change home page** — Covers PG-01 (See the home page). Done when The app does what the owner asked: change home page

Build now: T07

## The project

This app is one of 1 in Donkey; they share sign-in, roles, record types (Data schemas), files and translations.

Reuse these record types; never create a second one under a similar name, and never change one another app keeps (push only the schemas this plan owns):
- Calculation (kept by another app): sum, answer, workedOutBy, workedOutAt, Create, Read, Update, Delete, Roles, UserIds and 1 more
- PageWording (kept by another app; read by Donkey website): pageKey, heading, intro, Create, Read, Update, Delete, Roles, UserIds, Permissions and 5 more
- Product (kept by another app; read by Donkey website): name, description, pricePence, group, medicineNote, visible, photoFileId, sortOrder, Create, Read and 5 more
