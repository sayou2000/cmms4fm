---
name: list-filters
description: Traps when adding or changing a list filter in cmms4fm - SearchCriteria, SpecificationBuilder, a /<entity>/search endpoint, WrapperSpecification, enum filters, File associations, or a debounced search input on a list page. Use before touching any of these; several filters here have silently returned nothing.
---

# Adding a list filter


List pages post a `SearchCriteria` to `/<entity>/search`; `SpecificationBuilder` joins every
`FilterField` with **AND**. Two things follow, and both have already produced filters that
silently return nothing:

- **Enums are stored as ordinals.** `2026_01_10_1768015926_enums_type.xml` converted those
  columns to `SMALLINT`, and `WrapperSpecification.getRealValue` converts an incoming string
  to an enum only for `PRIORITY`, `STATUS` and `JS_DATE`, and only in the `in` branch. A
  filter carrying `"IMAGE"` therefore compares a string against a number. A new enum filter
  needs an `EnumName` entry plus a `case` — i.e. an API change. Ordinal storage also means a
  new enum constant may only be appended, never inserted.
- **Controllers append their own filter fields.** `FileController.search` adds
  `hidden eq false`, and `createdBy eq <own id>` for users without the view-other
  permission. A client-side filter on the same field is ANDed with that one, so it can only
  ever narrow to nothing. Check the controller before offering a field in the UI.

Two more traps in the same area:

- **`query.distinct(true)` is not a safe fix for the duplicate rows** an `inm` (many-to-many)
  filter produces. Work orders sort by `asset.name`, `location.name`, `category.name` and
  `primaryUser.firstName`; Postgres rejects `SELECT DISTINCT` with an `ORDER BY` expression
  that is not in the select list, so the page 500s as soon as both are active. Use an
  IN-subquery on the root id instead of a join if this ever needs fixing.
- **`File`'s to-many sides are not all wired to the table that holds the data.**
  `File.assets` mirrors `Asset.files` onto `t_asset_file_associations` and works.
  `File.workOrders` originally mapped `T_WorkOrder_File_Associations`, but attachments live
  in `work_order_files` — the default name Hibernate derives because `WorkOrderBase.files`
  declares no `@JoinTable`. Both tables exist, so `ddl-auto: validate` passes and the wrong
  one simply stays empty. `File.parts`, `File.locations` and `File.Requests` have not been
  checked; `request_files` next to `t_request_file_associations` suggests the same split.

Search inputs are debounced with `useMemo(..., [])`, which freezes the closure. Read
`criteria` through a ref (`WorkOrders/index.tsx`, `Files/index.tsx`) — the `Parts.tsx`
version closes over `criteria` directly and only survives because that page has no other
filters.
