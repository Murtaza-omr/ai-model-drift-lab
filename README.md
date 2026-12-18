# 📉 مختبر انحراف نماذج الذكاء الاصطناعي ومراقبتها | AI Model Drift Lab

**المبرمج مرتضى / Programmer Mortada** — هندسة ذكاء اصطناعي | AI Engineering

🔴 **المعاينة الحية | Live preview:** https://murtaza-omr.github.io/ai-model-drift-lab/
🌐 **منصة المبرمج مرتضى | Mortada Platform:** https://murtaza-omr.github.io/

## العربية
أداة MLOps حقيقية منتشرة في أمريكا وأوروبا (مثل Evidently AI وArize وWhyLabs) ونادرة بالعربية في الشرق الأوسط: قارن بيانات التدريب/المرجع ببيانات الإنتاج الحالية واكتشف انحراف البيانات قبل أن يتدهور نموذجك بصمت.

- **حسابات حقيقية لكل عمود** على بياناتك: PSI بسلال عشرية من المرجع، اختبار Kolmogorov–Smirnov (D وp)، تباعد Jensen–Shannon، مسافة Wasserstein بوحدات العمود، وانحراف الفئات (TVD، فئات جديدة/مختفية)، ونسب المفقود.
- **لوحة تحكم بارزة**: أعمدة مقارَنة/منحرفة/متوسطة/مستقرة، أعلى ومتوسط PSI، درجة صحة بيانات، رسم PSI لكل عمود مع خطي العتبة، ورسم توزيع مرجع مقابل حالي للعمود المحدد.
- عتبات PSI قابلة للتعديل (افتراضياً <0.10 مستقر، 0.10–0.25 متوسط، ≥0.25 انحراف)، تصفية وفرز، تفاصيل كل عمود بالضغط عليه.
- تصدير تقرير JSON/CSV ونسخ ملخص. **كل التحليل محلي في متصفحك** — بياناتك لا تغادر جهازك.
- ثنائي اللغة عربي RTL / إنجليزي LTR، ومساعد **صابونة AI** 🔴 داخل المشروع يجيب عن المشروع وبياناتك الحالية.

### طريقة الاستخدام
1. الصق أو ارفع CSV المرجع (بيانات التدريب أو فترة سابقة).
2. الصق أو ارفع CSV الحالي بنفس أسماء الأعمدة.
3. اضغط «حلّل الانحراف الآن» وراجع الأعمدة الحمراء أولاً.
4. عدّل عتبات PSI إن لزم — الحكم يتحدث فوراً.
5. صدّر التقرير وشاركه مع فريقك قبل إعادة تدريب النموذج.

## English
A real MLOps tool common in the US and Europe (like Evidently AI, Arize, WhyLabs) and rare in Arabic in the Middle East: compare training/reference data with current production data and detect data drift before your model silently degrades.

- **Real per-column computation** on your data: PSI with reference-decile bins, Kolmogorov–Smirnov test (D and p), Jensen–Shannon divergence, Wasserstein distance in column units, categorical drift (TVD, new/vanished categories), and missing rates.
- **Prominent dashboard**: compared/drifted/moderate/stable columns, max and mean PSI, data-health score, PSI bar chart with threshold lines, and reference-vs-current distribution chart for the selected column.
- Adjustable PSI thresholds (default <0.10 stable, 0.10–0.25 moderate, ≥0.25 drift), filtering and sorting, click any row for details.
- Export JSON/CSV reports and copy a summary. **All analysis is local in your browser** — your data never leaves your device.
- Fully bilingual Arabic RTL / English LTR, with the **Sabouna AI** 🔴 assistant inside answering about the project and your current data.

### How to use
1. Paste or upload the reference CSV (training data or a past period).
2. Paste or upload the current CSV with the same column names.
3. Press “Analyze drift now” and check the red columns first.
4. Adjust PSI thresholds if needed — verdicts update instantly.
5. Export the report and share it with your team before retraining.

## التواصل | Contact
- 📷 Instagram: [@hd34](https://instagram.com/hd34)
- 📞 [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
