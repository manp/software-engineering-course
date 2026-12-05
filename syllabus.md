# سرفصل درس مهندسی نرم‌افزار — ۱۴۰۵-۱

سازمان‌دهی سرفصل بر اساس فازهای چرخه حیات توسعه نرم‌افزار (SDLC) و مطابق کتاب:

> Dennis, A., Wixom, B., Roth, R. (2022). *Systems Analysis and Design*, 8th ed., Wiley.

| بخش | فاز SDLC | مباحث | فصل‌ها |
|---|---|---|---|
| ۱ | Planning | معرفی SDLC، نقش‌ها، انتخاب و مدیریت پروژه | ۱–۲ |
| ۲ | Analysis | تعیین نیازها، **Use Case**، **مدل‌سازی فرآیند (Activity)**، **مدل داده (Class)**، **تعامل (Sequence)** و نرمال‌سازی | ۳–۵ |
| ۳ | Design | انتخاب راهکار، معماری سیستم، طراحی رابط کاربری، ذخیره‌سازی داده، طراحی برنامه | ۶–۱۰ |
| ۴ | Implementation | ساخت و تست، انتقال و مدیریت تغییر، توسعه چابک (Agile/Scrum) | ۱۱–۱۳ |

## جلسات

### بخش ۱ — Planning
- [جلسه ۰ — مفاهیم پایه](sessions/0-intro/index.md)
  - [بدهی فنی](sessions/0-intro/01-technical-debt.md)
  - [چرخهٔ حیات توسعه نرم‌افزار](sessions/0-intro/02-sdlc.md)
  - [متدولوژی‌ها](sessions/0-intro/03-methodologies.md)

### بخش ۲ — Analysis (چهار نمودار UML)

| جلسه | نمودار | سؤال اصلی | مطلب |
|---|---|---|---|
| ۱ | **Use Case** | چه کسی، چه کاری؟ | [مرجع کامل](sessions/1-analysis/02-use-case-diagram.md) · [اصول و مدل‌سازی](sessions/1-analysis/01-principles-modeling-use-case.md) |
| ۳ | **Activity** | جریان کار چطور پیش می‌رود؟ | [مرجع کامل](sessions/3-activity/01-activity-diagram.md) |
| ۴ | **Class** | چه داده‌ای نگه داشته می‌شود؟ | [مرجع کامل](sessions/4-class/01-class-diagram.md) |
| ۵ | **Sequence** | چه پیامی، به چه کسی، کِی؟ | [مرجع کامل](sessions/5-sequence/01-sequence-diagram.md) |

- [جلسه ۱ — تحلیل: اصول، مدل‌سازی و Use Case](sessions/1-analysis/index.md)
- [جلسه ۲ — اسکرام: از تئوری تا اجرا](sessions/2-scrum/index.md)
- [جلسه ۳ — مدل‌سازی فرآیند: Activity](sessions/3-activity/index.md)
- [جلسه ۴ — مدل داده: Class](sessions/4-class/index.md)
- [جلسه ۵ — مدل‌سازی تعامل: Sequence](sessions/5-sequence/index.md)

> **ترتیب پیشنهادی:** Use Case → Activity → Class → Sequence.
> Use Case «چه کاری» را می‌دهد؛ Activity «چطور پیش می‌رود»؛ Class «چه داده‌ای لازم است»؛ و Sequence «تعامل فنی» را که پل ورود به فاز Design است.

## ابزار رسم

همهٔ نمودارها در این درس **متنی** رسم می‌شوند تا در گیت بمانند و تغییراتشان قابل دیف باشد:

- [Mermaid](https://mermaid.js.org/) — در Markdown همین مخزن و در گیت‌هاب رندر می‌شود
- draw.io — برای خروجی تصویری رسمی (SVG/PNG)
- PlantUML — جایگزین متنی با پشتیبانی کامل‌تر UML

هر مطلب آموزشی، در انتها نمونهٔ کد Mermaid دارد که آمادهٔ کپی است.
