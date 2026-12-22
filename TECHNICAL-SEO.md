# TECHNICAL-SEO — مواصفات SEO التقنية

## النطاق والروابط
- `fortelese.com` (وwww) — apex يحوّل 301 إلى www.
- الحفاظ على المسارات القديمة ذات القيمة.
- لا حذف قبل بيانات الأداء.
- لا تحويل جماعي غير مدروس.
- مراجعة `/ar/` القديمة بقرار من البيانات.

## الفهرسة
- sitemap: `sitemap-index.xml` + `sitemap-0.xml` (140 رابطًا).
- robots.txt صحيح · canonical ذاتي.
- لا noindex بالخطأ (الحالي: 404 وoffline فقط).
- 404 مفيدة.

## السرعة (Mobile-first)
- CSS خارجي (5 ملفات، تخزين سنة).
- صور WebP/AVIF + lazy + أبعاد.
- خطوط: 3 أوزان (400/500/600) — مراجعة 500.
- لا JS غير ضروري.

## البيانات المنظمة
`Organization` · `WebSite` · `Article` · `BreadcrumbList` فقط.
لا FAQ أو تقييمات إن لم تكن البيانات فعلية.

## الأوامر
`node scripts/check-links.mjs dist` · `node scripts/build-csp.mjs dist`
