<div dir="rtl">

# Safe Home Lab

<p align="center"><img src="../../assets/home-lab.svg" alt="Kali on NAT, targets on an isolated network" width="85%"></p>

**الهدف:** يكون عندك Kali شغالة، وجهاز هدف واحد على الاقل، وكلها معزولة بطريقة آمنة.

## 1) جهّز Kali

كل الخيارات (VirtualBox، VMware، UTM، WSL، المتصفح) مع الاختيار الافتراضي والخطوات موجودة في:
**[Kali Setup](../../choices/01-kali-setup/README.md)**

## 2) اضف جهاز هدف

هذه اجهزة **مصابة عن قصد** عشان تتدرب عليها. شغّلها **على Host-only او Internal Network فقط**، ولا تحطها على Bridged او على الانترنت.

| الهدف | ايش هو | السعر |
|---|---|---|
| <img src="https://cdn.simpleicons.org/owasp/000000/ffffff" width="16" height="16" alt=""> [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/) | تطبيق Web حديث فيه ثغرات مقصودة. يفيدك في وحدة Web Attacks | مجاني |
| <img src="https://cdn.simpleicons.org/github/181717/ffffff" width="16" height="16" alt=""> [DVWA](https://github.com/digininja/DVWA) | تطبيق Web بسيط بمستويات صعوبة | مجاني |
| <img src="https://cdn.simpleicons.org/metasploit" width="16" height="16" alt=""> [Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/) | Linux قديم فيه خدمات مصابة **(Classic)** | مجاني |
| [VulnHub](https://www.vulnhub.com/) | مكتبة كبيرة من الاجهزة المصابة الجاهزة | مجاني |

> بديل بدون تثبيت: الـrooms في TryHackMe تشغّل لك الهدف عندهم، وتوصل له من AttackBox او عن طريق الـVPN.

## 3) تاكد ان كل شي شغال

- [ ] ‏Kali تشتغل، وغيّرت كلمة المرور الافتراضية.
- [ ] اخذت Snapshot نظيفة.
- [ ] جهاز الهدف على شبكة معزولة، و Kali تقدر توصل له (جرّب `ping`).
- [ ] جهاز الهدف **ما** يقدر يوصل للانترنت.
- [ ] تقدر تتصل بـTryHackMe عن طريق الـVPN (او تستخدم AttackBox).

**التالي:** [Linux Command Line](../03-linux-command-line/README.md)

</div>
