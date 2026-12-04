<div dir="rtl">

# Notes

<p align="center"><img src="https://cdn.simpleicons.org/notion/000000/ffffff" width="56" height="56" alt="Notion">&nbsp;&nbsp;&nbsp;<img src="https://cdn.simpleicons.org/obsidian" width="56" height="56" alt="Obsidian"></p>

بعد شهر بتنسى الامر اللي ضبط معك، وفي كل box جديد بتحتاج ترجع له بسرعة. فالفكرة انك تبني **Cheat Sheet خاصة فيك** تكبر معك.

## الخيارات باختصار

| الخيار | وين تنحفظ الملفات | السعر | الحلو فيه | المشاكل |
|---|---|---|---|---|
| <img src="https://cdn.simpleicons.org/notion/000000/ffffff" width="16" height="16" alt=""> **Notion** | على سيرفراتهم (Cloud) |  اغلب الميزات اللي تحتاجها مجانية | سهل، فيه قوالب، وتفتحه من اي جهاز | يحتاج انترنت، وبياناتك عندهم |
| <img src="https://cdn.simpleicons.org/obsidian" width="16" height="16" alt=""> **Obsidian** | ملفات Markdown على جهازك | مجاني بالكامل | سريع، يشتغل بدون انترنت، والملفات عندك | المزامنة بين الاجهزة مدفوعة (تقريباً 4$ بالشهر)، او تسويها بنفسك عن طريق Git |
| **CherryTree** | ملف واحد على جهازك | مجاني ومفتوح المصدر | مرتب على شكل شجرة | شكله قديم، واحسن شي على Linux و Windows |

## الاختيار الافتراضي

- ‏**Notion** اذا تحب تبدا بسرعة وتفتح ملاحظاتك من اي مكان. (بنزل لكم Template تقدروا تسوون له import لـNotion.)
- ‏**Obsidian** اذا تحب ملفاتك تكون عندك وتشتغل بدون انترنت.

اي واحد منهم يكفي.

## كيف ترتب الـCheat Sheet

رتّبها حسب **التقنية**، وليس حسب الـbox. يعني بدل صفحة اسمها "Box Lame"، خلي عندك صفحة "SMB" وحط فيها كل شي تتعلمه عن SMB من اي box.

```
Cheat Sheet/
├── 01 Recon/        (nmap، enumeration لكل خدمة)
├── 02 Web/          (SQLi، XSS، File Upload، ...)
├── 03 Shells/       (reverse shells، تثبيت الـshell)
├── 04 Linux PrivEsc/
├── 05 Windows PrivEsc/
├── 06 Active Directory/
└── Boxes/           (الـLab Notes لكل box، واربطها بالصفحات اللي فوق)
```

## انتبه

- لا تحط passwords تخصك في اي اداة cloud.
- اذا تستخدم Obsidian، سوي backup للمجلد كل فترة.

## مصادر

- <img src="https://cdn.simpleicons.org/notion/000000/ffffff" width="16" height="16" alt=""> [Notion](https://www.notion.com/)
- ‏<img src="https://cdn.simpleicons.org/obsidian" width="16" height="16" alt=""> [Obsidian](https://obsidian.md/) و [اعلان انه صار مجاني للشغل](https://obsidian.md/blog/free-for-work/)
- [CherryTree](https://www.giuspen.net/cherrytree/)

**ارجع الى:** [Setup Choices](../README.md)

</div>
