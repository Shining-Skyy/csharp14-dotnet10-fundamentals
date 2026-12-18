# Chapter 01 — Hello, C#! Welcome, .NET!

در این فصل محیط توسعه را راه‌اندازی کردیم، با **ساختار .NET** (نسخه‌ها، Runtime و SDK، کامپایل دومرحله‌ای) آشنا شدیم و **اولین برنامه‌های Console** را ساختیم.

## 📦 پروژه‌ها

| پروژه | نوع | هدف |
|---|---|---|
| [`HelloCS`](./HelloCS) | Console App (top-level program) | اولین برنامه + دیدن کد پنهانی که compiler می‌سازد |
| [`AboutMyEnvironment`](./AboutMyEnvironment) | Console App (بدون top-level statements) | دیدن ساختار کلاسیک `Program` و `Main` + اطلاعات محیط اجرا |
| `NoProject` *(اختیاری)* | فایل `.cs` بدون پروژه | اجرای مستقیم یک فایل C# با ویژگی file-based apps در C# 14 |

---

## 👋 HelloCS

**کاری که انجام دادیم:** برای شروع یک Console App ساختیم و پیام **«Hello, C#!»** را چاپ کردیم.

**چیزهایی که با این پروژه یاد گرفتیم:**

- ساخت پروژه با template ‏**Console App** روی **.NET 10 (LTS)**
- اجرا با **Debug | Start Without Debugging** (سبک‌تر است و console بعد از اجرا بسته نمی‌شود)
- باز کردن فایل **`HelloCS.csproj`** و دیدن `net10.0` به‌عنوان target framework
- پوشه‌های **`bin`** و **`obj`** که compiler می‌سازد (و هر وقت پاک شوند دوباره ساخته می‌شوند)
- فایل خودکار **`HelloCS.GlobalUsings.g.cs`** که namespaceهایی مثل `System` را سراسری import می‌کند
- **top-level programs**: compiler کلاس `Program` و متد **`<Main>$`** را خودش می‌سازد
- با پرتاب یک exception کد پنهان را آشکار کردیم و با `typeof(Program).Namespace` دیدیم که کلاس `Program` **بدون namespace** (مقدار `<null>`) تعریف می‌شود

**کد نهایی (`Program.cs`):**

```csharp
Console.WriteLine("Hello, C#!");

string name = typeof(Program).Namespace ?? "<null>";
Console.WriteLine($"Namespace: {name}");

throw new Exception(); // فقط برای نشان دادن متد پنهان <Main>$
```

**خروجی:**

```text
Hello, C#!
Namespace: <null>
Unhandled exception. System.Exception: Exception of type 'System.Exception' was thrown.
   at Program.<Main>$(String[] args) in ...\Program.cs:line ...
```

---

## 🖥️ AboutMyEnvironment

**کاری که انجام دادیم:** پروژه‌ی دومی به همان solution اضافه کردیم، این بار با گزینه‌ی **Do not use top-level statements**، تا ساختار **کلاسیک** برنامه را ببینیم، یعنی همان چیزی که compiler در پروژه‌ی قبلی پشت صحنه می‌نویسد.

**چیزهایی که یاد گرفتیم:**

- ساختار کامل: **`namespace`** ← **`class Program`** ← **`static void Main(string[] args)`**
- فرق مهم با `HelloCS`: اینجا namespace برابر **اسم پروژه** است
- اضافه کردن پروژه‌ی دوم با **File | Add | New Project…**
- تنظیم **Startup Project** روی **Current selection** برای جابه‌جایی راحت بین پروژه‌ها
- Visual Studio برنامه را از مسیر **`<project>\bin\Debug\net10.0`** اجرا می‌کند (برای کار با فایل‌ها در فصل‌های بعد مهم است)

**کد (`Program.cs`):**

```csharp
namespace AboutMyEnvironment
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.WriteLine(Environment.CurrentDirectory);
            Console.WriteLine(Environment.OSVersion.VersionString);
            Console.WriteLine("Namespace: {0}",
                typeof(Program).Namespace ?? "<null>");
        }
    }
}
```

**خروجی نمونه** (مسیر و نسخه‌ی سیستم‌عامل روی هر دستگاه فرق می‌کند):

```text
C:\...\Chapter01\AboutMyEnvironment\bin\Debug\net10.0
Microsoft Windows NT 10.0.xxxxx.0
Namespace: AboutMyEnvironment
```

---

## 📄 NoProject *(اختیاری)*

**ویژگی جدید C# 14:** اجرای مستقیم یک فایل `.cs` **بدون فایل پروژه**.

**فایل `hello.cs`:**

```csharp
Console.WriteLine("Hello World with no project file!");
```

**اجرا (در terminal، داخل همان پوشه):**

```bash
dotnet run hello.cs
```

**خروجی:**

```text
Hello World with no project file!
```

> محدودیت فعلی: فقط **یک فایل C#** پشتیبانی می‌شود. این قابلیت در Visual Studio نیست و فقط از طریق خط فرمان است.

---

## ✅ جمع‌بندی فصل

- ادیتور (Visual Studio یا VS Code) فقط یک **نما** روی فایل‌های پروژه است. در نهایت ابزار **`dotnet`** پروژه را به `.dll` یا `.exe` تبدیل می‌کند.
- **کامپایل دومرحله‌ای:** C# ← IL (با Roslyn) ← کد native (با JIT داخل CLR)
- **LTS** و **STS** از نظر کیفیت فرقی ندارند؛ فقط مدت پشتیبانی متفاوت است.
- **SDK** شامل Runtime به‌اضافه‌ی ابزارهای build است.
