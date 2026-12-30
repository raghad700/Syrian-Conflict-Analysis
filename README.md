# صوت الضحايا | Syrian Conflict Analysis · 2011–2023

[اقرأ التقرير النهائي بالعربية](https://drive.google.com/file/d/1nJdePwmc4Fhl58x7lp9vgYSvcJXmkGE4/view?usp=drive_link) · [Python notebook](./Syria_t5.ipynb) · [Power BI](./syria.pbix) · [English overview](#english-overview)

**رغد الجباوي** · تدريب تحليل البيانات لدى Yasmeen AI عام 2025 · المصدر UCDP

هذا المشروع هو أكثر من مجرد تحليل بيانات؛ إنه محاولة لـ سرد القصص المنسية وإسماع صوت الضحايا من خلال الأرقام. يهدف التحليل إلى التعمق في ملف النزاعات السورية (2011-2023) لتقديم رؤى لا تكتفي بالإحصائيات، بل تغوص في التفاصيل الإنسانية وتكشف عن الأنماط العميقة بخلفية موضوعية وغير متحيزة. تم التركيز على معالجة البيانات الضخمة وغير المنظمة للوصول إلى حقائق تفيد الباحثين والمراكز الإنسانية.

## شو بيحكيلنا عدد الحوادث عن الخسارة البشرية؟

لو تسجّل بمحافظتين نفس عدد الحوادث خلال سنة، هل هالشي بيعني إنهن خسروا نفس عدد الأشخاص؟ لحتى نقرأ الصورة بشكل أوضح، قارنت بين عدد الحوادث وعدد الوفيات المسجّلة، وتتبّعت كيف تغيّر كل واحد منهن من سنة للتانية ومن محافظة للتانية.

## كيف اشتغلت على البيانات؟

- **الاستكشاف** — استخدمت Power BI لأشوف كيف توزّعت الحوادث عبر السنوات والمحافظات.
- **تجهيز البيانات** — عالجت التواريخ وأنواع البيانات باستخدام Python، ووحّدت كتابة أسماء المحافظات والمصادر حتى ما تظهر المحافظة نفسها بأكتر من اسم.
- **الموقع الجغرافي** — لما كان اسم المحافظة ناقص، استعنت بالإحداثيات لمحاولة تحديدها. هالخطوة بتأثّر على أيّ حوادث بتدخل بالمقارنة بين المحافظات.
- **التحليل** — قارنت الحوادث والوفيات المسجّلة حسب السنة والمحافظة ونوع العنف والأطراف المشاركة، وجمعت الرسوم وقراءتي إلها بالتقرير.

الأرقام بتوصف اللي توثّق ضمن بيانات UCDP. تغطية الأحداث ممكن تختلف بين منطقة والتانية، ولهيك انخفاض عدد الحوادث المسجّلة لحاله ما بيكفي لنستنتج إنّ العنف انخفض بنفس النسبة.

## English overview

Would two governorates with the same number of recorded incidents also have similar death tolls? I explored this question using UCDP records for Syria from 2011 to 2023, comparing incidents and reported fatalities by year, governorate, type of violence and actors involved.

I used Power BI for initial exploration and Python to standardize dates, governorate names and source names. Where location labels were missing, I used geographic coordinates to help identify the governorate. Differences in reporting coverage can limit comparisons across places and years.

## Project files

| Resource | What you’ll find |
| --- | --- |
| [Final Arabic report](https://drive.google.com/file/d/1nJdePwmc4Fhl58x7lp9vgYSvcJXmkGE4/view?usp=drive_link) | Full narrative, charts and interpretation |
| [Jupyter notebook](./Syria_t5.ipynb) | Data preparation and analysis in Python |
| [Power BI file](./syria.pbix) | Download and open in Power BI Desktop |
| [UCDP data](https://drive.google.com/file/d/1JVKYM79yNt_Hwx1A0tpV-CLzqLf_SndO/view?usp=drive_link) | Project dataset on Google Drive |
| [Repository PDF](./صوت%20الضحايا.pdf) | PDF stored with the original project files |

### Python setup

Install the libraries listed for this project and check the dataset path in the notebook before running it.

```bash
pip install pandas numpy matplotlib seaborn plotly
```
