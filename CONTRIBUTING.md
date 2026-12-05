# المساهمة في رشيد | Contributing to Rasheed

شكرًا لاهتمامك! رشيد مشروع مجتمعي، وكل مساهمة، صغيرة أو كبيرة، تفرق.
Thank you for your interest! Rasheed is a community project, and every contribution matters.

---

## من يقدر يساهم؟ | Who can contribute?

**مختصو الحوكمة والمخاطر والامتثال (بدون برمجة):**

- تعبئة ضوابط الأطر الناقصة: نظام حماية البيانات الشخصية (PDPL)، إطار ساما للأمن السيبراني، NIST CSF، CIS، COBIT، COSO
- اقتراح أو مراجعة الربط بين ضوابط الأطر المختلفة
- مراجعة دقة النصوص العربية والإنجليزية ومطابقتها للمصدر الرسمي
- الإبلاغ عن تحديثات تنظيمية جديدة

**GRC practitioners (no coding needed):**

- Fill in missing framework controls: PDPL, SAMA CSF, NIST CSF, CIS, COBIT, COSO
- Propose or review cross-framework control mappings
- Review Arabic/English text accuracy against the official source
- Report new regulatory updates

**Developers:**

- Fix bugs, add tests, improve docs
- Work on the extraction, framework, knowledge-graph, RAG, and agent packages in `packages/`

---

## الخطوات | Steps

1. **اختر مهمة | Pick a task.** Browse [issues](https://github.com/rasheed-grc/ai-grc-assistant-new/issues), especially those labeled `good first issue`. For anything larger, open an issue first so we can agree on the approach.
2. **انسخ المستودع | Fork** the repo and create a branch: `git checkout -b feat/pdpl-controls`.
3. **نفّذ التعديل | Make your change.** Follow the existing structure (see the section on framework data below).
4. **شغّل الفحوصات | Run the checks** (for code changes):

   ```bash
   make bootstrap
   make lint && make typecheck && make test
   ```

5. **افتح طلب دمج | Open a pull request** and fill in the PR template. Explain *what* changed and *why*.

---

## إضافة بيانات إطار تنظيمي | Adding framework data

- Each framework lives in `frameworks/<framework-id>/<version>/definition.json`, with a `metadata.yaml` alongside it. Use `frameworks/nca-ecc/` as the reference example, and check `frameworks/schema/` for the expected shape.
- **اذكر المصدر الرسمي | Cite the official source:** the regulator's document name, version, and publication date. Only official regulator publications are accepted as a source.
- Keep control IDs exactly as the regulator numbers them.
- Provide both Arabic and English text where the regulator publishes both. If you translate a text yourself, mark it as an unofficial translation.
- Cross-framework mappings go in `frameworks/mappings/`. Explain the reasoning for any non-obvious mapping in your PR.

---

## قواعد عامة | Ground rules

- **No secrets.** Never commit API keys, passwords, or `.env` files. Use `.env.example` for placeholders.
- **No client or confidential data.** Do not add real organizations' policies, evidence, or assessments.
- Be respectful and constructive in issues and reviews.
- Not sure about something? Open an issue and ask. Questions are welcome.

## الرخصة | License

By contributing, you agree that your contributions are licensed under the [Apache License 2.0](./LICENSE), the same license as the project.
