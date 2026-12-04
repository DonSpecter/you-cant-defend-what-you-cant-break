<div dir="rtl">

# Networking Basics

<p align="center"><img src="https://cdn.simpleicons.org/wireshark" width="56" height="56" alt="Wireshark"></p>

**الهدف:** تفهم كيف الاجهزة تتواصل مع بعض: IP، و Ports، و TCP و UDP، و DNS، و HTTP. وتقدر تقرا packet capture بسيط.

## ‏1) Guided: تعلّم

- ‏<img src="https://cdn.simpleicons.org/tryhackme" width="16" height="16" alt=""> [Pre Security](https://tryhackme.com/path/outline/presecurity) (TryHackMe، جزئياً مجاني): ركّز على وحدتين: **Network Fundamentals** و **How The Web Works**.
- ‏[Professor Messer: Network+](https://www.professormesser.com/) (مجاني): فيديوهات قصيرة. تابع فيديوهات المواضيع اللي ما فهمتها فقط، ما تحتاج تتابع الكورس كامل.

## ‏2) Semi-guided: طبّق

الـTCP handshake اللي بتدوّر عليه في Wireshark:

<p align="center"><img src="../../assets/tcp-handshake.svg" alt="TCP three-way handshake" width="75%"></p>

<!-- TODO screenshot: Wireshark showing the 3-way handshake -->

- شغّل **Wireshark** على Kali، وافتح اي موقع عادي، وحاول تلقى: الـDNS request، والـTCP handshake (SYN، SYN-ACK، ACK)، والـHTTP request.
- ‏<img src="https://cdn.simpleicons.org/wireshark" width="16" height="16" alt=""> [Wireshark Sample Captures](https://wiki.wireshark.org/SampleCaptures) (مجاني): ملفات pcap جاهزة تتدرب عليها.
- ‏[Subnetting Practice](https://subnettingpractice.com/) (مجاني): تمارين subnetting، كررها لحد ما تصير سهلة.

## ‏3) Open: اختبر نفسك

افتح اي ملف pcap من Sample Captures وجاوب بدون مساعدة:
- كم جهاز يتواصل في الملف؟ وايش الـIPs؟
- ايش البروتوكولات اللي فيه؟
- فيه بيانات مكشوفة (clear text)؟

## مراجع

- ‏<img src="https://cdn.simpleicons.org/wireshark" width="16" height="16" alt=""> [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) (مجاني)
- الـports المشهورة: 21، 22، 23، 25، 53، 80، 110، 139، 143، 443، 445، 3306، 3389، 5985. احفظها.

**التالي:** [Scripting Basics](../05-scripting-basics/README.md)

</div>
