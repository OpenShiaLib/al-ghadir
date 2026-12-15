# Source QA — al-ghadir (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 717 |
| blocks | 62131 |
| source → extracted chars | 8,595,006 → 8,658,328 (0.0% lost) |
| print page markers | 6382 |
| footnote refs / bodies | 18491 / 18433 |

## Blocking (0)

- none

## Warnings (17)

- duplicate chapter title x2: «حرف الألف»
- duplicate chapter title x2: «حرف الطاء المهملة»
- duplicate chapter title x2: «حرف العین المهملة»
- duplicate chapter title x2: القول الفصل
- duplicate chapter title x11: تعريف مرکز
- duplicate chapter title x9: محتویات الکتاب
- duplicate chapter title x2: بقیة شعراء الغدیر فی القرن الثالث
- duplicate chapter title x4: الشاعر
- duplicate chapter title x2: کلُّ الناس أفقه من عمر
- duplicate chapter title x2: شعراء الغدیر فی القرن التاسع
- duplicate chapter title x2: أبو بکر فی کفّة المیزان
- 605 paragraph(s) shorter than 12 chars — check for fragments
- 21 chapter(s) with <=2 blocks
- 16 chapter title(s) repeated as the chapter's first paragraph
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز; تعريف مرکز
- 600 footnote reference(s) with no body (first: ch-004: ['2'])
- 538 orphan footnote body(ies) (first: ch-005: ['1'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
