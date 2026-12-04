<div dir="rtl">

# Kali Setup

<p align="center"><img src="https://cdn.simpleicons.org/kalilinux" width="72" height="72" alt="Kali Linux"></p>

نظام Kali Linux فيه اغلب ادوات الـOffensive Security جاهزة. ما تحتاج تمسح نظامك عشانه، تقدر تشغّله داخل **Virtual Machine (VM)** او حتى من المتصفح.

## الخيارات باختصار

| الخيار | يشتغل على | السعر | الحلو فيه | المشاكل |
|---|---|---|---|---|
| <img src="https://cdn.simpleicons.org/virtualbox" width="18" height="18" alt="VirtualBox"> **VirtualBox** | Windows، Linux، Mac (Intel) | مجاني ومفتوح المصدر | سهل، شروحاته كثيرة، و Kali لها VM جاهزة له | ابطا شوي من VMware. على Apple Silicon يشتغل من نسخة 7.1، بس لسا جديد وفيه مشاكل |
| <img src="https://cdn.simpleicons.org/vmware/607078/ffffff" width="18" height="18" alt="VMware"> **VMware Workstation Pro / Fusion Pro** | Windows، Linux، Mac | مجاني للاستخدام الشخصي من 2024 | اسرع واثبت، و Kali لها VM جاهزة له | التحميل يحتاج حساب Broadcom، وخطواته مزعجة شوي |
| **UTM** | Mac (Apple Silicon) | مجاني | انسب خيار لاجهزة M1/M2/M3/M4، و Kali لها صفحة رسمية له | النسخة هنا ARM64، فبعض الادوات المبنية لـx86 ما تشتغل مباشرة |
| **WSL2 + Win-KeX** | Windows 10/11 | مجاني | خفيف وسريع، يفتح Kali كانه برنامج عادي | يستخدم نفس شبكة جهازك، يعني **ما فيه عزل**. وبعض ادوات الشبكة ممكن ما تشتغل صح |
| <img src="https://cdn.simpleicons.org/tryhackme" width="18" height="18" alt="TryHackMe"> <img src="https://cdn.simpleicons.org/hackthebox" width="18" height="18" alt="Hack The Box"> **من المتصفح** (TryHackMe AttackBox / HTB Pwnbox) | اي جهاز | مجاني بوقت محدود | بدون تثبيت، حتى من جهاز ضعيف | المجاني محدود (AttackBox ساعة باليوم)، وما تقدر تبني مختبرك الخاص |

## الاختيار الافتراضي

- **عندك Windows او Linux او Mac Intel، و RAM فيه 8GB او اكثر:** حمّل **VM جاهزة من Kali** وشغّلها على **VirtualBox** (او VMware اذا تحب اداء افضل).
- **عندك Mac فيه Apple Silicon (M1 وفوق):** استخدم **UTM** مع نسخة Kali الخاصة بـApple Silicon.
- **جهازك ضعيف او ما تقدر تثبّت برامج:** ابدا بـ**AttackBox** من TryHackMe، وانتقل لـVM لما يصير عندك جهاز اقوى.
- ‏**WSL2:** حلو كـterminal سريع على Windows، بس لا تعتمد عليه كبيئة منعزلة بالكامل لانه متشارك مع نظام تشغيلك.

## ايش تحتاج؟

- ‏**RAM:** اقل شي 8GB (تعطي Kali منها 4GB). الاريح 16GB، خصوصاً لو بتشغّل اكثر من VM مع بعض.
- **المساحة:** خلي عندك 30GB فاضية على الاقل لـKali، وزيادة لكل جهاز هدف تضيفه بعدين.
- **المعالج:** فعّل الـ**Virtualization** (VT-x / AMD-V) من الـBIOS اذا طلع لك خطا بسببها.

## الخطوات (لاي برنامج VM)

1. حمّل Kali من الموقع الرسمي **بس**: [kali.org/get-kali](https://www.kali.org/get-kali/). اختر **Virtual Machines** للنسخة الجاهزة.
2. امشِ على الدليل الرسمي حسب برنامجك:
   - ‏[Kali على VirtualBox](https://www.kali.org/docs/virtualization/install-virtualbox-guest-vm/)
   - ‏[Kali على VMware](https://www.kali.org/docs/virtualization/install-vmware-guest-vm/)
   - ‏[Kali على UTM](https://www.kali.org/docs/virtualization/install-utm-guest-vm/)
   - ‏[Kali على WSL](https://www.kali.org/docs/wsl/wsl-preparations/) و [Win-KeX للواجهة](https://www.kali.org/docs/wsl/win-kex/)
3. اول ما تشغّلها، غيّر كلمة المرور الافتراضية (`kali` / `kali`) بامر `passwd`.
4. حدّث النظام: `sudo apt update && sudo apt full-upgrade -y`
5. خذ **Snapshot** وسمّها "نظيفة". اذا خرّبت شي بعدين، ترجع لها بدقيقة.

## الشبكة والعزل (مهم)

<p align="center"><img src="../../assets/home-lab.svg" alt="Kali on NAT, targets on an isolated network" width="85%"></p>

- خلي **Kali** على **NAT**، لانها تحتاج انترنت للتحديثات وللاتصال بـTryHackMe و HTB عن طريق VPN.
- **الاجهزة الهدف** (الاجهزة المصابة اللي تحمّلها عشان تتدرب) لازم تكون **معزولة**: حطها على **Host-only** او **Internal Network** بس.
- لا تحط جهاز هدف على **Bridged**، لانه بيصير مكشوف لكل الاجهزة اللي على شبكتك.
- لا تشغّل اجهزة مصابة على WSL2 او OrbStack، لانهم يستخدمون نفس شبكة جهازك.

## مصادر ثانية

- ‏[Kali Documentation](https://www.kali.org/docs/) (مجاني): المرجع الرسمي لاي مشكلة.
- ‏[VirtualBox Downloads](https://www.virtualbox.org/wiki/Downloads) (مجاني)
- ‏[VMware Workstation Pro: صفحة الاستخدام الشخصي المجاني](https://docs.vmware.com/en/VMware-Workstation-Pro/17/com.vmware.ws.using.doc/GUID-47B91650-BCBE-49EE-997B-91AA0DBBAF04.html)
- ‏[UTM](https://mac.getutm.app/) (مجاني)

**ارجع الى:** [Setup Choices](../README.md)

</div>
