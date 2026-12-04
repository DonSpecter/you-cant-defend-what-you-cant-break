<div dir="rtl">

# Safe Home Lab

<p align="center"><img src="https://cdn.simpleicons.org/kalilinux" width="56" height="56" alt="Kali Linux"></p>

**الهدف:** تتاكد ان Kali شغالة صح وجاهزة للتدريب.

## 1) جهّز Kali

كل الخيارات (VirtualBox، VMware، UTM، WSL، المتصفح) مع الاختيار الافتراضي والخطوات موجودة في:
**[Kali Setup](../../choices/01-kali-setup/README.md)**

## 2) تاكد ان كل شي شغال

- [ ] ‏Kali تشتغل، وغيّرت كلمة المرور الافتراضية (`passwd`).
- [ ] حدّثت النظام: `sudo apt update && sudo apt full-upgrade -y`
- [ ] الانترنت شغال داخل Kali (جرّب `ping -c 3 kali.org`).
- [ ] اخذت Snapshot نظيفة بعد التحديث (اذا تستخدم VM).
- [ ] تقدر تتصل بـTryHackMe عن طريق الـVPN (او تستخدم AttackBox).

## 3) قاعدة وحدة

هاجم بس الاجهزة اللي تملكها، او الاجهزة اللي في لابات المنصات. اجهزة الهدف بتضيفها للاب الخاص فيك في وحدة Recon.

**التالي:** [Linux Command Line](../03-linux-command-line/README.md)

</div>
