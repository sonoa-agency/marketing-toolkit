# عدة التسويق للوكالات (Marketing Toolkit)

أدوات Python صغيرة ومفيدة لفرق التسويق ووكالات الإعلان، تعمل من سطر الأوامر، **بدون أي مكتبات خارجية** (المكتبة القياسية فقط). من تطوير [وكالة صُنع](https://sonoa.online)، و**أدوات داخلية بنستخدمها في شغلنا، مش مشروع عميل**.

## إيه اللي بيوضحه؟

- **أتمتة المهام المتكررة**: روابط UTM، خطة نشر، حساب معدل تفاعل: الشغل اليدوي اللي بياخد وقت كل حملة.
- **كود بايثون نضيف بدون اعتماديات**: أي حد يشغل الأدوات على أي جهاز فيه Python 3.
- **مخرجات جاهزة للاستخدام**: CSV يفتح في Excel وGoogle Sheets، وترميز `utf-8-sig` عشان العربي يظهر صح.

## الأدوات

### 1. باني روابط UTM (`utm-builder/`)

يولّد روابط تتبع نظيفة للحملات ويحفظ سجلها في CSV.

```bash
python3 utm-builder/utm_builder.py https://sonoa.online/offer \
    --source facebook --medium cpc --campaign eid_2026 --log links.csv
```

- يطبّع المدخلات تلقائياً (حروف صغيرة، `_` بدل المسافات) لتقارير Analytics نظيفة.
- يحافظ على أي معاملات موجودة أصلاً في الرابط.
- `--log` يبني أرشيفاً لكل روابط حملاتك في ملف واحد.

### 2. مولّد تقويم المحتوى (`content-calendar/`)

يولّد خطة نشر أسبوعية (CSV يفتح في Excel وGoogle Sheets) بتوزيع متوازن لمحاور المحتوى على المنصات.

```bash
python3 content-calendar/content_calendar.py --weeks 4 \
    --pillars "تعليمي,عرض خاص,قصة عميل,ترفيهي,منتج" \
    --platforms "facebook,instagram,tiktok" --out calendar.csv
```

- يوزع المحاور بالتناوب ويقترح فكرة ووقت نشر لكل منشور.
- أفكار المنشورات والأوقات في قواميس أعلى الملف، عدّلها حسب كل عميل.
- الترميز `utf-8-sig` حتى تظهر العربية صحيحة في Excel.

### 3. حاسبة معدل التفاعل (`engagement-calculator/`)

تحسب معدل التفاعل (بالمتابعين أو بالوصول) وتقيّمه مقابل متوسطات المجال.

```bash
python3 engagement-calculator/engagement_calculator.py \
    --likes 340 --comments 45 --shares 60 --followers 12000
```

## التقنيات

Python 3.8+ والمكتبة القياسية فقط، بدون `pip install` لأي شيء.

## الرخصة

MIT: استخدمها وعدّلها بحرية.

---

# Marketing Toolkit

Small, dependency-free Python command-line tools for marketing teams and agencies. Built by [Sonoa Agency](https://sonoa.online). These are **internal tools we use in our own work, not client work**.

## What it demonstrates

- **Automating the repetitive parts**: UTM links, a publishing plan, an engagement rate, the manual work that eats time on every campaign.
- **Clean Python with no dependencies**: anyone can run the tools on any machine with Python 3.
- **Output you can use straight away**: CSVs that open in Excel and Google Sheets, with `utf-8-sig` encoding so Arabic displays correctly.

## The tools

### 1. UTM builder (`utm-builder/`)

Generates clean campaign tracking links and logs them to a CSV.

```bash
python3 utm-builder/utm_builder.py https://sonoa.online/offer \
    --source facebook --medium cpc --campaign eid_2026 --log links.csv
```

- Normalizes input (lowercase, `_` instead of spaces) for clean Analytics reports.
- Keeps any parameters the link already had.
- `--log` builds one archive of every campaign link.

### 2. Content calendar generator (`content-calendar/`)

Generates a weekly publishing plan (CSV ready for Excel and Google Sheets) with a balanced spread of content pillars across platforms.

```bash
python3 content-calendar/content_calendar.py --weeks 4 \
    --pillars "educational,offer,client story,entertainment,product" \
    --platforms "facebook,instagram,tiktok" --out calendar.csv
```

- Rotates the pillars and suggests an idea and a posting time for each post.
- Post ideas and times live in dictionaries at the top of the file, edit them per client.
- `utf-8-sig` encoding so Arabic displays correctly in Excel.

### 3. Engagement calculator (`engagement-calculator/`)

Computes engagement rate (by followers or by reach) and rates it against industry benchmarks.

```bash
python3 engagement-calculator/engagement_calculator.py \
    --likes 340 --comments 45 --shares 60 --followers 12000
```

## Stack

Python 3.8+ and the standard library only, with no `pip install`.

## License

MIT licence: use and modify freely.
