<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# تومل

**قراءة TOML وكتابتها**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

تقرأ الحزمة ملفات الإعداد بصيغة TOML 1.0 في وثيقة من الجداول والقيم، وتكتب الوثائق بصيغة TOML.

## الميزات

- الجداول والمصفوفات ومصفوفات الجداول والجداول المضمنة
- التحقق من صحة التواريخ والأوقات
- تحتفظ الأعداد والتواريخ بالنص الذي كتبت به
- التعشيش محدود بـ 512 مستوى

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add toml
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `تومل.محلل` | `toml.parser` | التحليل والوثائق والقيم |
| `تومل.كاتب` | `toml.writer` | الكتابة |

## ملاحظات

- لا تبقى التعليقات ولا التنسيق الأصلي عند كتابة الوثيقة ثانية.

## الترخيص

[MIT](LICENSE)

</div>
