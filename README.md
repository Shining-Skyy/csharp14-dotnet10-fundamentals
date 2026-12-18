# C# 14 and .NET 10 — تمرین‌ها و یادداشت‌های یادگیری

![.NET](https://img.shields.io/badge/.NET-10-512BD4)
![C#](https://img.shields.io/badge/C%23-14-239120)

این مخزن، **مسیر یادگیری شخصی من** از کتاب *C# 14 and .NET 10 – Modern Cross-Platform Development Fundamentals* است. هر فصل یک پوشه‌ی جدا دارد که شامل پروژه‌هایی است که **خودم موقع مطالعه‌ی کتاب نوشته و اجرا کرده‌ام**.

#### 🎯 هدف و چشم‌انداز مطالعه

- هدف از مطالعه این کتاب، به‌روزرسانی دانش نسبت به آخرین قابلیت‌ها، ویژگی‌ها و تغییرات نسخه‌های جدید C# و .NET و همگام شدن با روند تکامل این اکوسیستم است.


> ⚠️ این مخزن **رسمی نیست** و ارتباطی با نویسنده یا ناشر ندارد. فقط برای اهداف آموزشی است


## 📖 درباره‌ی کتاب

| | |
|---|---|
| **عنوان** | C# 14 and .NET 10 – Modern Cross-Platform Development Fundamentals |
| **نویسنده** | Mark J. Price |
| **ویرایش** | دهم (Tenth Edition) |
| **ناشر** | Packt Publishing |

کتاب در دو بخش کلی پیش می‌رود:
- **فصل‌های ۱ تا ۱۱:** یادگیری زبان C# و کتابخانه‌های .NET با **برنامه‌های Console**
- **فصل‌های ۱۲ تا ۱۵:** توسعه‌ی وب مدرن با ASP.NET Core، Blazor و Minimal API

---

## 🛠️ ابزارها و محیط

- **IDE اصلی:** Visual Studio 2026
- **ادیتور کمکی:** VS Code (به‌همراه افزونه‌ی C# Dev Kit)
- **.NET SDK:** نسخه‌های 8، 9 و 10 (پروژه‌ها روی **.NET 10** هدف‌گذاری شده‌اند)
- **زبان:** C# 14

---

## 📊 پیشرفت

| فصل | عنوان | وضعیت |
|---|---|---|
| 01 | Hello, C#! Welcome, .NET! | ✅ انجام شد |
| 02 | Speaking C# | ✅ انجام شد |
| 03 | Controlling Flow, Converting Types, and Handling Exceptions | 🚧 در حال انجام |
| 04 | Writing, Debugging, and Testing Functions | ⬜ |
| 05 | Building Your Own Types with Object-Oriented Programming | ⬜ |
| 06 | Implementing Interfaces and Inheriting Classes | ⬜ |
| 07 | Packaging and Distributing .NET Types | ⬜ |
| 08 | Working with Common .NET Types | ⬜ |
| 09 | Working with Files, Streams, and Serialization | ⬜ |
| 10 | Working with Data Using Entity Framework Core | ⬜ |
| 11 | Querying and Manipulating Data Using LINQ | ⬜ |
| 12 | Introducing Modern Web Development Using .NET | ⬜ |
| 13 | Building Websites Using ASP.NET Core | ⬜ |
| 14 | Building Interactive Web Components Using Blazor | ⬜ |
| 15 | Building and Consuming Web Services | ⬜ |

---

## 📁 ساختار مخزن

```text
csharp14-dotnet10-fundamentals/
├── README.md
├── Chapter01/
│   ├── README.md
│   ├── Chapter01.slnx
│   ├── HelloCS/
│   └── AboutMyEnvironment/
├── Chapter02/
│   ├── README.md
│   ├── Chapter02.slnx
│   ├── Vocabulary/
│   ├── Numbers/
│   ├── Variables/
│   ├── Formatting/
│   ├── Arguments/
│   └── Exercise_Numbers/
└── Chapter03/
    └── ...
```

هر پوشه‌ی `ChapterXX` یک **solution** مستقل دارد و داخل آن هر تمرین یک **project** جداست. هر فصل یک `README.md` دارد که توضیح می‌دهد هر پروژه چه کاری انجام می‌دهد.

---

## ▶️ اجرای پروژه‌ها

**پیش‌نیاز:** نصب [.NET 10 SDK](https://dotnet.microsoft.com/download)

### با Visual Studio
1. فایل solution فصل موردنظر (مثلاً `Chapter01.slnx`) را باز کنید.
2. روی solution راست‌کلیک کنید ← **Configure Startup Projects…** ← **Current selection**.
3. روی پروژه‌ی دلخواه کلیک کنید تا Startup Project شود.
4. از منوی **Debug | Start Without Debugging** استفاده کنید.

### با خط فرمان (CLI)
```bash
cd Chapter01
dotnet run --project HelloCS
```

> بعضی پروژه‌ها (مثل `Arguments` در فصل ۲) **آرگومان** می‌گیرند. جزئیاتش در README همان فصل آمده است.

---

## 📝 نکات
- این مخزن **متن کتاب را شامل نمی‌شود**. برای مطالعه‌ی کتاب، لطفاً نسخه‌ی اصلی را تهیه کنید و از نویسنده و ناشر حمایت کنید.

---

## 📜 حقوق

کتاب و محتوای آن متعلق به **Mark J. Price** و **Packt Publishing** است. این مخزن صرفاً حاصل تمرین‌های شخصی برای یادگیری است.
