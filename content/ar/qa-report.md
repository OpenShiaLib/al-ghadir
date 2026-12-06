# Source QA — al-ghadir (ar)

**Verdict:** source QA clean

| metric | value |
|---|---|
| chapters | 673 |
| blocks | 102799 |
| source → extracted chars | 8,656,799 → 8,658,930 (-0.025% lost) |
| print page markers | 6371 |
| footnote refs / bodies | 18542 / 18457 |

## Blocking (0)

- none

## Warnings (16)

- duplicate chapter title x42: اشارة
- duplicate chapter title x2: «حرف الألف»
- duplicate chapter title x2: «حرف العین المهملة»
- duplicate chapter title x2: القول الفصل
- duplicate chapter title x11: تعريف مرکز
- duplicate chapter title x9: محتویات الکتاب
- duplicate chapter title x2: بقیة شعراء الغدیر فی القرن الثالث
- duplicate chapter title x4: الشاعر
- duplicate chapter title x2: کلُّ الناس أفقه من عمر
- duplicate chapter title x2: أبو بکر فی کفّة المیزان
- 1 junk paragraph(s) ('-', 'Unknown', ...)
- 1668 paragraph(s) shorter than 12 chars — check for fragments
- 15 chapter(s) with <=2 blocks
- 1 chapter title(s) repeated as the chapter's first paragraph
- back-matter chapter(s), decide keep/mark: تعريف مرکز; تعريف مرکز; تعريف مرکز
- 81 footnote reference(s) with no body (first: ch-006: ['2'])

---
Publish only when **Blocking = 0** (`tools/pipeline.py publish`).
