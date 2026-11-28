# Kaggle Python Exercise (Reviewed & Fixed Fork)

> **Language / زبان:** [English](#english) | [فارسی](#persian)

---

<a name="english"></a>
## English

### Overview

This repository contains the Jupyter Notebook exercises from the **[Kaggle Learn — Python](https://www.kaggle.com/learn/python)** course.

- **This Fork:** https://github.com/HaamiData/kaggle-python-exercise-master
- **Original Repository (Upstream):** https://github.com/rejRoky/kaggle-python-exercise

The purpose of this fork is to review, complete, and fix bugs, incomplete exercises, and formatting/style issues present in the original notebooks.

### Repository Contents

The repository includes all 7 exercise notebooks in lesson order:

| # | Lesson | Notebook | Status in This Fork |
|---:|---|---|---|
| 1 | Syntax, Variables, and Numbers | [`exercise-syntax-variables-and-numbers.ipynb`](exercise-syntax-variables-and-numbers.ipynb) | Reviewed & Fixed |
| 2 | Functions and Getting Help | [`exercise-functions-and-getting-help.ipynb`](exercise-functions-and-getting-help.ipynb) | Reviewed & Fixed |
| 3 | Booleans and Conditionals | [`exercise-booleans-and-conditionals.ipynb`](exercise-booleans-and-conditionals.ipynb) | Reviewed & Fixed |
| 4 | Lists | [`exercise-lists.ipynb`](exercise-lists.ipynb) | Reviewed & Fixed |
| 5 | Loops and List Comprehensions | [`exercise-loops-and-list-comprehensions.ipynb`](exercise-loops-and-list-comprehensions.ipynb) | Reviewed & Fixed |
| 6 | Strings and Dictionaries | [`exercise-strings-and-dictionaries.ipynb`](exercise-strings-and-dictionaries.ipynb) | Reviewed & Fixed |
| 7 | Working with External Libraries | [`exercise-working-with-external-libraries.ipynb`](exercise-working-with-external-libraries.ipynb) | Reviewed & Fixed |

### Summary of Fixes in This Fork

- **`exercise-syntax-variables-and-numbers.ipynb`**
  - Removed leftover `____` placeholder references in Questions 0 and 1, and removed the redundant `to_smash = -1` assignment in Question 4.
  - Uncommented `q3.a.solution()` so credit is recorded when running on Kaggle.
  - Applied PEP 8 spacing and expression cleanups (`area = pi * (radius ** 2)`, `a, b = b, a`).
- **`exercise-functions-and-getting-help.ipynb`**
  - Updated the `to_smash` docstring to document the optional `n_friends=3` parameter and added a multi-friend doctest example.
  - Uncommented `q2.solution()` so credit is recorded when running on Kaggle.
  - Uncommented and fixed all three buggy code cells in Question 4 (`round_to_two_places` typo, `min(abs(x), abs(y))` argument count, and `return y` indentation inside `f(x)`).
  - Applied PEP 8 spacing cleanups.
- **`exercise-booleans-and-conditionals.ipynb`**
  - Cleaned up `sign`, `to_smash`, `concise_is_negative`, `wants_all_toppings`, `wants_plain_hotdog`, `exactly_one_sauce`, and `exactly_one_topping` (removed leftover `pass` placeholders and fixed PEP 8 spacing).
  - Uncommented `q2.solution()`.
  - Implemented a basic-strategy `should_hit` agent for the optional Blackjack simulation (Question 7).
- **`exercise-lists.ipynb`**
  - Replaced `len(...)` calls in Question 4 (`lengths`) with direct predicted values (`[3, 2, 0, 2]`) as requested by the exercise.
  - Completed `fashionably_late(arrivals, name)` in Question 5.
- **`exercise-loops-and-list-comprehensions.ipynb`**
  - Fixed the critical indentation bug in `estimate_average_slot_payout(n_runs)` where `return win / n_runs` was inside the `for` loop (exiting after 1 run instead of averaging all `n_runs`), and added a `100000`-run call.
  - Removed the leftover debug `print(meals)` statement in `menu_is_boring`, renamed the misleading loop variable `array` to `ele` in `elementwise_greater_than`, and applied PEP 8 spacing cleanups.
- **`exercise-strings-and-dictionaries.ipynb`**
  - Replaced `len(...)` calls in Questions `0a`–`0e` with explicit predicted lengths (`0`, `7`, `7`, `3`, `1`).
  - Implemented `multi_word_search(doc_list, keywords)` in Question 3 reusing `word_search`.
- **`exercise-working-with-external-libraries.ipynb`**
  - Fixed `prettify_graph` y-axis label from `"Bottom"` to `"Balance"` and added `$` tick formatting for the bonus requirement.
  - Fixed the loop variable bug in `best_items` (counting `winner_item_counts[item]` instead of racer index `i`).
  - Uncommented `q1.solution()` and `q2.solution()`.

### How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/HaamiData/kaggle-python-exercise-master.git
   cd kaggle-python-exercise-master
   ```
2. Open any `.ipynb` file in **Kaggle Notebooks**, **JupyterLab / Jupyter Notebook**, or **VS Code**.
3. **Note:** Automated grading helpers (`q1.check()`, `q1.solution()`, `jimmy_slots`, `luigi_analysis`) depend on Kaggle's `learntools` package, which is pre-installed in the Kaggle Notebook environment.

---

<a name="persian"></a>
## فارسی (Persian)

<div dir="rtl">

### معرفی پکیج

این مخزن شامل فایل‌های تمرینی دورهٔ **[پایتون کگل (Kaggle Learn — Python)](https://www.kaggle.com/learn/python)** در قالب نوت‌بوک‌های Jupyter است.

- **آدرس این فورک (مخزن اصلاح‌شده):** https://github.com/HaamiData/kaggle-python-exercise-master
- **آدرس مخزن اصلی (Upstream):** https://github.com/rejRoky/kaggle-python-exercise

هدف از ایجاد این فورک، بررسی، تکمیل بخش‌های ناتمام، رفع باگ‌های کدی و اصلاح نگارش (PEP 8) در تمرین‌های مخزن اصلی بوده است.

### فهرست فایل‌های مخزن

این پکیج شامل هر ۷ نوت‌بوک تمرینی دوره به ترتیب درس‌هاست:

| شماره | موضوع درس | نام فایل | وضعیت در این فورک |
|---:|---|---|---|
| ۱ | نحو، متغیرها و اعداد | [`exercise-syntax-variables-and-numbers.ipynb`](exercise-syntax-variables-and-numbers.ipynb) | بررسی و اصلاح شده |
| ۲ | توابع و دریافت راهنما | [`exercise-functions-and-getting-help.ipynb`](exercise-functions-and-getting-help.ipynb) | بررسی و اصلاح شده |
| ۳ | مقادیر بولی و شرط‌ها | [`exercise-booleans-and-conditionals.ipynb`](exercise-booleans-and-conditionals.ipynb) | بررسی و اصلاح شده |
| ۴ | لیست‌ها | [`exercise-lists.ipynb`](exercise-lists.ipynb) | بررسی و اصلاح شده |
| ۵ | حلقه‌ها و List Comprehension | [`exercise-loops-and-list-comprehensions.ipynb`](exercise-loops-and-list-comprehensions.ipynb) | بررسی و اصلاح شده |
| ۶ | رشته‌ها و دیکشنری‌ها | [`exercise-strings-and-dictionaries.ipynb`](exercise-strings-and-dictionaries.ipynb) | بررسی و اصلاح شده |
| ۷ | کار با کتابخانه‌های خارجی | [`exercise-working-with-external-libraries.ipynb`](exercise-working-with-external-libraries.ipynb) | بررسی و اصلاح شده |

### خلاصهٔ اصلاحات انجام‌شده

- **`exercise-syntax-variables-and-numbers.ipynb`**
  - حذف نشانگرهای جاگذاری باقی‌مانده (`____`) در تمرین‌های ۰ و ۱ و حذف خط تکراری `to_smash = -1` در تمرین ۴.
  - خارج‌کردن `q3.a.solution()` از حالت کامنت برای ثبت امتیاز در کگل.
  - اصلاح فاصله‌گذاری و نگارش عبارت‌ها مطابق PEP 8 (`area = pi * (radius ** 2)` و `a, b = b, a`).
- **`exercise-functions-and-getting-help.ipynb`**
  - به‌روزرسانی `docstring` تابع `to_smash` برای توضیح آرگومان `n_friends=3` و افزودن مثال تست.
  - خارج‌کردن `q2.solution()` از حالت کامنت برای ثبت امتیاز در کگل.
  - رفع کامل خطاهای سه سلول تمرین ۴ (`round_to_two_places`، `min(abs(x), abs(y))` و اصلاح تورفتگی `return y` در `f(x)`).
  - اصلاح فاصله‌گذاری کدها مطابق PEP 8.
- **`exercise-booleans-and-conditionals.ipynb`**
  - پاک‌سازی دستورهای اضافهٔ `pass` و اصلاح فاصله‌گذاری در توابع تمرین‌های ۱، ۲، ۴، ۵ و ۶.
  - خارج‌کردن `q2.solution()` از حالت کامنت.
  - پیاده‌سازی استراتژی بازی بلک‌جک در تابع اختیاری `should_hit` (تمرین ۷).
- **`exercise-lists.ipynb`**
  - جایگزینی مقدار مستقیم `[3, 2, 0, 2]` به‌جای فراخوانی `len()` در تمرین ۴ (`lengths`).
  - تکمیل پیاده‌سازی تابع `fashionably_late(arrivals, name)` در تمرین ۵.
- **`exercise-loops-and-list-comprehensions.ipynb`**
  - رفع باگ بحرانی تورفتگی در تابع `estimate_average_slot_payout(n_runs)` که در آن `return win / n_runs` داخل حلقهٔ `for` قرار داشت و پس از اولین اجرا خارج می‌شد؛ به‌همراه افزودن اجرای `100000` باره.
  - حذف `print(meals)` آزمایشی در `menu_is_boring`، تغییر نام متغیر گمراه‌کنندهٔ `array` به `ele` در `elementwise_greater_than` و اصلاح فاصله‌گذاری PEP 8.
- **`exercise-strings-and-dictionaries.ipynb`**
  - جایگزینی مقادیر پیش‌بینی‌شدهٔ مستقیم (`0`، `7`، `7`، `3`، `1`) در تمرین‌های `0a` تا `0e`.
  - پیاده‌سازی تابع `multi_word_search(doc_list, keywords)` در تمرین ۳ با استفادهٔ مجدد از `word_search`.
- **`exercise-working-with-external-libraries.ipynb`**
  - اصلاح برچسب محور عمودی نمودار در `prettify_graph` از `"Bottom"` به `"Balance"` و افزودن فرمت دلار (`$`) برای بخش امتیازی.
  - رفع باگ متغیر حلقه در `best_items` (استفاده از `winner_item_counts[item]` به‌جای اندیس `i`).
  - خارج‌کردن `q1.solution()` و `q2.solution()` از حالت کامنت.

### نحوهٔ اجرا

1. مخزن را کلون کنید:
   ```bash
   git clone https://github.com/HaamiData/kaggle-python-exercise-master.git
   cd kaggle-python-exercise-master
   ```
2. فایل‌های `.ipynb` را در **Kaggle Notebooks**، **JupyterLab / Jupyter Notebook** یا **VS Code** باز کنید.
3. **نکته:** توابع بررسی خودکار پاسخ‌ها (`q*.check()` و `q*.solution()`) و ماژول‌های `jimmy_slots` و `luigi_analysis` به کتابخانهٔ `learntools` نیاز دارند که به‌صورت پیش‌فرض در محیط Kaggle نصب است.

</div>
