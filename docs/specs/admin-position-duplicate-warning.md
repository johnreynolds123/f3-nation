# Warning before adding a position F3 Nation already has

> Human designer: John Reynolds (@johnreynolds123)

## 1. Summary

An editor adding a position in Admin is told when F3 Nation already provides
it, so regions use the shared position instead of making a copy. It is a
warning, not a block: a region can still add a position of its own.

## 2. Context & links

- App affected: admin.
- Issue: https://github.com/F3-Nation/f3-nation/issues/2345
- Key code: [position editor](../../apps/admin/src/app/_components/modal/admin-positions-modal.tsx)
  and [position router](../../packages/api/src/router/position.ts).
- Related: [Position organization levels](admin-position-org-level.md).

## 3. User stories

- As an editor adding a position, I want to be warned when it already exists at
  the nation level, so that I don't create a duplicate.
- As an editor whose region needs its own position, I want to add it anyway,
  even when its name resembles a national one.

## 4. Acceptance criteria (testable, non-contradictory)

A **national position** is an active position with no organization, at any
level, so every org at its level can use it.

- **AC-1** — GIVEN Add Position WHEN the name matches a national position (AC-2)
  THEN a message shows under Name: "F3 Nation already has **<name>** (<level>).
  You can assign people to it instead of adding a new position." The level is
  the Org Level's display label, or "All levels" when it has none.
- **AC-2** — Names are compared ignoring case, spaces and punctuation,
  including straight and curly apostrophes. A name matches when one or more
  whole words in a row spell a national position's name: "siteq", "Site-Q" and
  "Stag's Breath SiteQ" all match Site Q, and "Composite Quilt" does not.
  "AOQ" also counts as Site Q, and "Comz", "Commz" and "Comz Q" as CommzQ,
  while those national positions exist.
- **AC-3** — GIVEN a name that matches more than one national position THEN the
  message names the one with the longest match, and the first alphabetically
  when they tie.
- **AC-4** — WHEN the name, Org Level or Organization changes THEN the message
  follows the name alone: it shows at every Org Level and Organization, and
  goes when the name no longer matches. Screen readers are told when it
  appears.
- **AC-5** — GIVEN the message shows THEN **Save Changes** reads **Add anyway**,
  and clicking it saves the position exactly as Save Changes does, with no
  further prompt.
- **AC-6** — GIVEN no match THEN there is no message and the button reads Save
  Changes.
- **AC-7** — GIVEN Edit Position THEN no message shows, whatever the name.
- **AC-8** — GIVEN the national positions are loading or failed to load THEN
  no message shows and saving works as usual.

## 5. Roles & authorization (RBAC)

No change to who can add a position. National positions are already readable by
every signed-in user (`protectedProcedure`).

| Action                       | Allowed                                                                   | Explicitly denied                  |
| ---------------------------- | ------------------------------------------------------------------------- | ---------------------------------- |
| See the warning              | Anyone who can open Add Position                                          | —                                  |
| Add a position after warning | Editors and admins of the chosen organization; nation admins for national | Editors of unrelated organizations |

## 6. Out of scope / non-goals

- Refusing duplicates in the API: some similar names are deliberate, such as
  "Vice Nant'an".
- The Slack bot's New Position form.
- Warning about copies of another region's own positions.
- Finding or cleaning up existing duplicates.

## 7. Critical-path test cases

1. As a region editor, open Add Position and type "Site Q": the warning names
   Site Q and its level, and the button reads Add anyway (AC-1, AC-5).
2. Type "AOQ - Corporate", then "Comz", then "Nantan": each names the right
   national position (AC-2). Type "Coffeteria Q": no warning (AC-6).
3. With the warning showing, click Add anyway: the position is created for the
   chosen organization (AC-5).
4. Edit a region's existing "Site Q": no warning (AC-7).
5. Fail the national positions request: adding a position still works (AC-8).

## 8. Observability

No additional events or metrics are emitted.
