<div dir="rtl">

# Networking Basics

**الهدف:** تفهم كيف الأجهزة تتواصل مع بعض: IP، و Ports، و TCP و UDP، و DNS، و HTTP. وتقدر تقرأ packet capture بسيط.

## ‏1) Guided: تعلّم

- ‏[Pre Security](https://tryhackme.com/path/outline/presecurity) (TryHackMe، جزئياً مجاني): ركّز على وحدتين: **Network Fundamentals** و **How The Web Works**.
- ‏[Professor Messer: Network+](https://www.professormesser.com/) (مجاني): فيديوهات قصيرة. شاهد فيديوهات المواضيع اللي ما فهمتها فقط، ما تحتاج تشاهد الكورس كامل.

## ‏2) Semi-guided: طبّق

- شغّل **Wireshark** على Kali، وافتح أي موقع عادي، وحاول تلقى: الـDNS request، والـTCP handshake (SYN، SYN-ACK، ACK)، والـHTTP request.
- ‏[Wireshark Sample Captures](https://wiki.wireshark.org/SampleCaptures) (مجاني): ملفات pcap جاهزة تتدرب عليها.
- ‏[Subnetting Practice](https://subnettingpractice.com/) (مجاني): تمارين subnetting، كررها لحد ما تصير سهلة.

## ‏3) Open: اختبر نفسك

افتح أي ملف pcap من Sample Captures وجاوب بدون مساعدة:
- كم جهاز يتواصل في الملف؟ وإيش الـIPs؟
- إيش البروتوكولات اللي فيه؟
- فيه بيانات مكشوفة (clear text)؟

## مراجع

- ‏[Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/) (مجاني)
- الـports المشهورة: 21، 22، 23، 25، 53، 80، 110، 139، 143، 443، 445، 3306، 3389، 5985. احفظها.

**التالي:** [Scripting Basics](../05-scripting-basics/README.md)

</div>
