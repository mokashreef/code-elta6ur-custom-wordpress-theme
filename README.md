# كود التطور — دراسة حالة هندسية لقالب ووردبريس مخصص
# Code Elta6ur — Custom WordPress Theme Engineering Case Study

> **إشعار ملكية:** هذا المستودع **توثيق ودراسة حالة فقط**. الشيفرة المصدرية للقالب وملفات تنفيذه خاصة (Proprietary) ومستبعدة عمدًا من المستودع، ولا تُرخَّص للاستخدام أو النسخ أو التعديل أو إعادة التوزيع. التفاصيل في [`LICENSE`](LICENSE) و[`docs/ownership-and-license.md`](docs/ownership-and-license.md).

دراسة حالة معمارية ثنائية اللغة (عربي/إنجليزي) توثّق تصميم وبناء قالب ووردبريس مخصص من الصفر لمنصة كود التطور التعليمية — **[code-elta6ur.com](https://code-elta6ur.com/)** (موقع حي يتحقق منه الزائر) — بدل القوالب التجارية وبناة الصفحات الثقيلة.

## ما يحتويه المستودع فعلًا

- `README.ar.md`: دراسة الحالة الكاملة بالعربية (ملخص تنفيذي، تقنيات، منهجية، معمارية، أنظمة، تحزيم، إصدارات، اختبارات، أمان، نطاق، ملكية).
- `README.md` (هذا الملف): ملخص وفهرس للتوثيق، وليس ترجمة كاملة لدراسة الحالة العربية.
- `docs/` و`docs/ar/`: وثائق معمارية وميزات وقرارات هندسية وملكية/ترخيص بالإنجليزية والعربية.
- `LICENSE`: إشعار حقوق محفوظة صريح بأن القالب نفسه غير مشمول.
- **لا يوجد في المستودع:** أي ملف PHP/JS/CSS للقالب، ولا `style.css` قالب، ولا حزمة ZIP قابلة للتثبيت.

## القالب الموثَّق (خارج المستودع)

حسب التوثيق: الإصدار الحالي **1.2.5** على WordPress 6.0–6.7+ وPHP 8.0–8.3+، واجهة Vanilla JS (ES6+) دون jQuery أو أطر ثقيلة، CSS3 بخصائص منطقية ودعم RTL عربي أصيل، HTML5 دلالي يستهدف WCAG 2.1 AA، وأنماط Gutenberg أصلية. الأنظمة الموثقة تشمل جناح أدوات مطورين (30 أداة)، محاكي أكواد (15 لغة عبر مشغلات خارجية معزولة: Piston/Judge0/JDoodle)، نظام عضويات وتحفيز، وجناح صحة SEO (رصد 404، تحويلات 301، Schema.org، WP-CLI). هذه أرقام وادعاءات التوثيق نفسه؛ الكود غير متاح هنا للتحقق المستقل.

## قراءة التوثيق

ابدأ من [`README.ar.md`](README.ar.md) لدراسة الحالة العربية الكاملة، أو من فهرس الوثائق التالي:

| الموضوع | English | العربية |
|---|---|---|
| المعمارية | [Architecture](docs/architecture.md) | [المعمارية](docs/ar/architecture.md) |
| الميزات والأنظمة | [Features](docs/features.md) | [الميزات](docs/ar/features.md) |
| القرارات الهندسية | [Engineering decisions](docs/engineering-decisions.md) | [القرارات الهندسية](docs/ar/engineering-decisions.md) |
| نطاق المشروع | [Project scope](docs/project-scope.md) | [نطاق المشروع](docs/ar/project-scope.md) |
| الإصدارات والتحزيم | [Releases and packaging](docs/releases-and-packaging.md) | [الإصدارات والتحزيم](docs/ar/releases-and-packaging.md) |
| الأمان والخصوصية | [Security and privacy](docs/security-and-privacy.md) | [الأمان والخصوصية](docs/ar/security-and-privacy.md) |
| الاختبار وضمان الجودة | [Testing and QA](docs/testing-and-qa.md) | [الاختبار وضمان الجودة](docs/ar/testing-and-qa.md) |
| الملكية والترخيص | [Ownership and license](docs/ownership-and-license.md) | [الملكية والترخيص](docs/ar/ownership-and-license.md) |

## الترخيص

جميع الحقوق محفوظة © 2026 محمد أبو خشريف. التوثيق للاطلاع كمعرض أعمال؛ لا رخصة لأي برمجية مستبعدة.

---

*هندسة وتوثيق: محمد أبو خشريف (mohammad abu kashreef) — [GitHub](https://github.com/mokashreef) · [المنصة](https://code-elta6ur.com/)*
