# Chapter 02 — Speaking C#

این فصل درباره‌ی **مبانی زبان C#** است: دستور زبان و واژگان، انواع داده (متن، عدد، Boolean و ...)، تعریف متغیر و **فرمت‌بندی خروجی** در Console.

## 📦 پروژه‌ها

| پروژه | موضوع اصلی |
|---|---|
| [`Vocabulary`](./Vocabulary) | نسخه‌ی compiler، دستور زبان، namespaceها و واژگان C# |
| [`Numbers`](./Numbers) | انواع عددی، `double` در برابر `decimal`، مقادیر ویژه |
| [`Variables`](./Variables) | `object`، `dynamic`، `var`، `new` و مقادیر پیش‌فرض |
| [`Formatting`](./Formatting) | فرمت‌بندی خروجی و گرفتن ورودی از کاربر |
| [`Arguments`](./Arguments) | گرفتن آرگومان از خط فرمان |
| [`Exercise_Numbers`](./Exercise_Numbers) | تمرین پایان فصل: اندازه و محدوده‌ی typeهای عددی |

---

## 📚 Vocabulary

**کاری که انجام دادیم:** با واژگان و دستور زبان C# آشنا شدیم و ابزارهایی را دیدیم که compiler برایمان فراهم می‌کند.

- **نسخه‌ی compiler و زبان:** با `#error version` یک خطای عمدی ساختیم تا پیام `CS8304` نسخه‌ی compiler و **Language version: 14.0** را نشان بدهد. بعد آن خط را comment کردیم.
- **خطاهای ادیتور:** با خطای املایی و فراموش‌کردن semicolon، پنجره‌ی **Error List** را دیدیم.
- **Importing namespaces:**
  - فایل خودکار `Vocabulary.GlobalUsings.g.cs` را بررسی کردیم
  - با المان `<Using>` در `.csproj` namespace اضافه و حذف کردیم، کلاس `Console` را **static** و `Environment` را با **alias** (`Env`) import کردیم
- **وسعت واژگان C#:** با **reflection** تعداد typeها و متدها را در چند assembly شمردیم.

**نمونه از `.csproj`:**

```xml
<ItemGroup>
  <Using Remove="System.Threading" />
  <Using Include="System.Numerics" />
  <Using Include="System.Console" Static="true" />
  <Using Include="System.Environment" Alias="Env" />
</ItemGroup>
```

---

## 🔢 Numbers

**کاری که انجام دادیم:** انواع عددی را شناختیم و رفتارشان را با کد دیدیم.

- **اعداد صحیح** با سه نمادگذاری یکسان (`2_000_000`، باینری `0b_…` و هگزادسیمال `0x_…`) و چاپ با فرمت‌های `N0` و `X`
- **`sizeof`**، **`MinValue`** و **`MaxValue`** برای `int`، `double` و `decimal`
- **`double` در برابر `decimal`:** `0.1 + 0.2 == 0.3` با `double` برابر **false** و با `decimal` برابر **true** است
- **مقادیر ویژه:** `NaN`، `Epsilon`، `PositiveInfinity` و `NegativeInfinity`
- typeهای جدید **`Half`** و **`Int128`** (با فعال‌کردن `<AllowUnsafeBlocks>` برای `sizeof`)

**نتیجه‌ی کلیدی:**

```text
Using doubles:
0.1 + 0.2 does NOT equal 0.3
Using decimals:
0.1 + 0.2 equals 0.3
```

---

## 📦 Variables

**کاری که انجام دادیم:** روش‌های مختلف **تعریف متغیر** و ذخیره‌ی انواع داده را امتحان کردیم.

- **`object`:** هر نوع داده‌ای می‌گیرد، اما برای استفاده از عضوها (مثل `Length`) باید **cast** کرد
- **`dynamic`:** بدون cast عضو را صدا می‌زند، ولی خطاها فقط در **runtime** (`RuntimeBinderException`)
- **`ExpandoObject`:** اضافه‌کردن property در زمان اجرا
- **`var`:** استنتاج type در زمان compile
- **`new`** و **target-typed new** (`Person bob = new();`)
- **مقادیر پیش‌فرض** با `default` (مثلاً `int` ← 0، `string` ← `null`)

---

## 🖨️ Formatting

**کاری که انجام دادیم:** روش‌های **فرمت‌بندی متن** و **گرفتن ورودی** در Console را تمرین کردیم.

- فرمت با **آرگومان‌های موقعیتی** (`{0}`, `{1}`) و `string.Format`
- **Interpolated strings** (`$"..."`)
- **format stringها:** `N0`، `C` و جداکننده‌ی ستون (alignment) برای چاپ یک جدول:

```text
Name         Count
Apples       1,234
Bananas     56,789
```

- **فرمت سفارشی** اعداد (مثل `0.0%`)، و نمایش یک مقدار با چند فرمت: `Currency: $0.33, Percentage: 32.5%`
- گرفتن ورودی با **`ReadLine`** و **`ReadKey`** و هندل هشدار nullability با `?` و `!`
- ساده‌سازی کد با `<Using Include="System.Console" Static="true" />` در فایل پروژه

---

## ⌨️ Arguments

**کاری که انجام دادیم:** برنامه‌ای نوشتیم که از **خط فرمان آرگومان** می‌گیرد.

- دسترسی به آرگومان‌ها با `args` (که در top-level program پنهان است ولی وجود دارد) و چاپ آن‌ها با `foreach`
- تنظیم آرگومان در Visual Studio و فایل `Properties\launchSettings.json`
- استفاده از آرگومان‌ها برای تغییر **رنگ متن**، **رنگ پس‌زمینه** و **اندازه‌ی cursor**

**اجرا:**

```bash
dotnet run firstarg second-arg third:arg "fourth arg"
dotnet run red yellow 50
```

> تغییر اندازه‌ی cursor (`CursorSize`) فقط روی **Windows** پشتیبانی می‌شود.

---

## 🏁 Exercise_Numbers

**تمرین پایان فصل:** برنامه‌ای که برای هر type عددی **تعداد بایت** و **مینیمم و ماکزیمم** را چاپ می‌کند:

`sbyte` · `byte` · `short` · `ushort` · `int` · `uint` · `long` · `ulong` · `Int128` · `UInt128` · `Half` · `float` · `double` · `decimal`

---

## ✅ جمع‌بندی فصل

- **C# هیچ type‌ای تعریف نمی‌کند.** keywordهایی مثل `int` و `string` نام‌های مستعار typeهای .NET هستند (`System.Int32` و `System.String`).
- هر **statement** با `;` تمام می‌شود، **block** با `{ }` و **region** با `#region`.
- برای **پول** از `decimal` و برای اعداد حقیقی که با `==` مقایسه نمی‌شوند از `double` استفاده کن.
- از `object` و `dynamic` فقط وقتی لازم است استفاده کن.
- **target-typed new** (از C# 9) و `var` (فقط وقتی type بدیهی است) کد را مختصرتر می‌کنند.
