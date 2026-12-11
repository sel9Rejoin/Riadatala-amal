# Riadatala

منصة حجز متعددة الكوتشز (Multi-Tenant): محرك جدولة حتمي منفصل عن محرك المحادثة بالذكاء الاصطناعي، مع واجهة موحدة للتقاويم.

## الحالة
- **مُنجز (مدموج في `main`):** نواة محرك الجدولة: توفر بالمناطق الزمنية، حجز مؤقت ثم تأكيد صريح، منع الحجز المزدوج، مزامنة تقويم مع إعادة محاولة وحالة `failed_sync`، تقويم وهمي للاختبار، و18 اختباراً.
- **غير مبني بعد:** محوّل Google Calendar، طبقة المحادثة (Claude + Telegram)، التذكيرات، ربط الواجهة بالمحرك.

## تشغيل الاختبارات
```bash
python -m unittest discover -s tests -t . -v
```
يعمل CI تلقائياً على كل push وpull request (`.github/workflows/ci.yml`).

## الفروع والتراجع
- `main`: الفرع الرئيسي. التعديلات تدخل إليه عبر Pull Request فقط، ويُفضَّل Squash.
- **نقطة الرجوع قبل دمج PR #1:** الـcommit `bc527c0` (كان `main` يحوي `.gitignore` فقط). للتراجع: زر Revert في صفحة الـPR على GitHub، أو `git revert 1ab7d64`.
- `claude/stoic-euler-ia5zs5`: فرع التطوير السابق، محتفظ به مؤقتاً ولا يُحذف دون قرار المالك.

## إعدادات تحتاج تنفيذاً يدوياً من مالك المستودع
لم يتمكن الوكيل من تنفيذها بسبب صلاحيات الجلسة:
1. **الفرع الافتراضي:** Settings ← Branches ← Default branch ← اختر `main`.
2. **حماية `main`:** Settings ← Branches ← Add rule لـ`main`:
   - Require a pull request before merging.
   - Require status checks to pass: اختر `test`، مع Require branches to be up to date.
   - Block force pushes وBlock deletions.
3. **(اختياري) وسم نقطة الرجوع:** `git tag pre-merge-pr1 bc527c0 && git push origin pre-merge-pr1`.
