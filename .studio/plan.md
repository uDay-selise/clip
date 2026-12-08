# Plan 3 · Deeper main colour

The site's main colour changes from the orange #ff6a38 to a deeper orange, #c54a0d, so buttons, links and the small footer labels read clearly on every page. The Bold look and all the page content stay as they are.

**Build steps**
- [ ] **T06 Deeper main colour** — i want to change the color Done when The app does what the owner asked: i want to change the color

Build now: T06

## The project

This app is one of 1 in Donkey; they share sign-in, roles, record types (Data schemas), files and translations.

Reuse these record types; never create a second one under a similar name, and never change one another app keeps (push only the schemas this plan owns):
- Calculation (kept by another app): sum, answer, workedOutBy, workedOutAt, Create, Read, Update, Delete, Roles, UserIds and 1 more
- PageWording (kept by another app; read by Donkey website): pageKey, heading, intro, Create, Read, Update, Delete, Roles, UserIds, Permissions and 5 more
- Product (kept by another app; read by Donkey website): name, description, pricePence, group, medicineNote, visible, photoFileId, sortOrder, Create, Read and 5 more
