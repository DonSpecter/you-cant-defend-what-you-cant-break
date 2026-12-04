<div dir="rtl">

# Scripting Basics

<p align="center"><img src="https://cdn.simpleicons.org/gnubash/4EAA25/ffffff" width="56" height="56" alt="Bash">&nbsp;&nbsp;&nbsp;<img src="https://cdn.simpleicons.org/python" width="56" height="56" alt="Python"></p>

**الهدف:** تقدر تقرا script بسيط وتفهمه، وتكتب script صغير يوفّر عليك شغل يدوي. ما تحتاج تصير مبرمج.

## ‏1) Guided: تعلّم

**Bash** <img src="https://cdn.simpleicons.org/gnubash/4EAA25/ffffff" width="16" height="16" alt="">
- ‏[Linux Journey](https://labex.io/linuxjourney) (مجاني): اجزاء الـText-Fu والـvariables.
- ‏[The Linux Command Line (كتاب مجاني)](https://linuxcommand.org/tlcl.php): الجزء الرابع (Writing Shell Scripts).

**Python** <img src="https://cdn.simpleicons.org/python" width="16" height="16" alt="">
- ‏[Automate the Boring Stuff with Python](https://automatetheboringstuff.com/) (مجاني اونلاين): الفصول من 1 الى 6 تكفيك حالياً.

‏**PowerShell** (بتحتاجه بعدين في Windows)
- ‏[Under The Wire](https://underthewire.tech/) (مجاني): ابدا بلعبة **Century**.

## ‏2) Semi-guided: طبّق

اكتب هذه بنفسك:
1. ‏Bash script يقرا ملف فيه IPs، ويسوي `ping` لكل واحد، ويطبع اللي ردّوا.
2. ‏Python script يقرا ملف log ويطلع اكثر 5 IPs تكررت.
3. ‏Python script يرسل HTTP request لموقع (بمكتبة `requests`) ويطبع الـstatus code والـheaders.

## ‏3) Open: اختبر نفسك

- اكتب **port scanner بسيط** بـPython (مكتبة `socket`) يفحص اول 1000 port على جهاز في اي room من TryHackMe (عن طريق الـVPN). وقارن نتيجته بنتيجة `nmap`.

> هذه هي فكرة **Earn the tool**: لما تبني اداة بسيطة بنفسك، تفهم ايش تسوي الادوات الكبيرة.

## مراجع

- ‏<img src="https://cdn.simpleicons.org/python" width="16" height="16" alt=""> [Python Docs](https://docs.python.org/3/) (مجاني)
- ‏[ShellCheck](https://www.shellcheck.net/) (مجاني): يراجع الـBash script اللي كتبته ويطلّع اخطاءه.

**التالي:** [Am I Ready?](../06-am-i-ready/README.md)

</div>
