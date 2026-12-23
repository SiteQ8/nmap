<!-- logo -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="about/logo-dark.svg">
    <img src="about/logo.svg" height="84" alt="The nmap index">
  </picture>
</p>
<!-- /logo -->

# The nmap index

An index of the tools in this account that run nmap: what each one asks it for, and the command that starts it. There is no code here. nmap itself comes from the [Nmap project](https://nmap.org), which this page does not represent.

**Scan only networks you own or have written permission to test.**

## The tools

| Tool | What it asks nmap for | How it starts |
|---|---|---|
| [ThreatMapper Pro](https://github.com/SiteQ8/ThreatMapper) | `-sS -T4 -F`: the common ports of a whole network, to put its hosts in order of risk | `sudo .venv/bin/python threatmapper_pro.py -t 192.168.1.0/24 --format html` |
| [OWASP Top 10 Scanner](https://github.com/SiteQ8/owasp-top10-scanner) | `-sS -sV -O`: the ports and versions of one web server, before it tests the pages | `sudo .venv/bin/python owasp_scanner.py -t 192.168.1.10` |
| [KWT5h13ld](https://github.com/SiteQ8/KWT5h13ld) | `-sV -sC --top-ports 1000`: the services on the network your machine is in | `sudo ./kwt5h13ld.sh net-scan` |
| [OTAUD](https://github.com/SiteQ8/OTAUD) | `--script modbus-discover`, and the scripts for S7, DNP3, EtherNet/IP and BACnet: which industrial device answers | `sudo ./otaud.sh -t 192.168.1.20 -s full` |
| [KaliMCP](https://github.com/SiteQ8/KaliMCP) | Eight sets of options, from a quick look to every port, for a program that speaks MCP | `python3 scripts/kalimcp_server.py --port 7070` |

Industrial controllers can stop when they are scanned. Try OTAUD on a test bench before you take it near a plant.

## What changed since the last scan

Keep one scan as the baseline, scan again another day, and let `ndiff` print the difference. It belongs to nmap, and on Debian and Ubuntu it is a package of its own.

```bash
nmap -sn -oX baseline.xml 192.168.1.0/24
nmap -sn -oX today.xml 192.168.1.0/24
ndiff baseline.xml today.xml
```

A line that starts with `+` is new and one that starts with `-` is gone. `ndiff` ends with 1 when the two scans differ, so a scheduled job can send a message only on that day.

## The other side

[NetHawk](https://github.com/SiteQ8/NetHawk) finds a scan in a packet capture. It reports a host that tries 15 ports or more on another one, or the same port on 15 hosts or more, when seven in ten of its attempts get nowhere:

```bash
nethawk analyze capture.pcap
```

Scan your own network with one of the tools above, capture the traffic, and see whether NetHawk and your own monitoring both notice.

## What the options mean

| Option | What it asks for |
|---|---|
| `-sS` | A TCP scan that never completes the connection. It needs root |
| `-sV` | The version behind each open port |
| `-sC` | The default set of scripts |
| `-O` | A guess at the operating system. It needs root |
| `-F` | The 100 most common ports in place of 1000 |
| `--top-ports 1000` | The number of common ports to try |
| `-T4` | A faster pace, on a scale from 0 to 5 |
| `--script` | The scripts named after it |
| `-sn` | Which hosts answer, without looking at their ports |
| `-oX` | The result as an XML file |

<!-- about -->
## The author and the book

<a href="https://cyberingulf.3li.info/"><img src="about/books-en.webp" width="360" align="right" alt="The two books standing side by side, the English textbook in front and the Arabic reference behind it"></a>

The nmap index is by [Ali AlEnezi](https://3li.info), a senior security architect in Kuwait who leads security architecture at one of the largest financial institutions in the country and chairs cybersecurity risk committees in the financial sector in Kuwait and the Arabian Gulf.

Its information is used to update his textbook, [Cybersecurity in the Gulf](https://cyberingulf.3li.info/). The line for each tool is corrected whenever the tool changes what it asks nmap for, so the network chapter finds here a scan that runs as written. It adds:

- The options of nmap by purpose, from an inventory of a network to telling industrial devices apart (chapter 8, Network and Cloud Security, Residency and Sovereignty)
- An exercise from both sides: scan your own network, then look for the scan in its traffic (chapter 19, Security Operations, Threat Intelligence and Incident Response)

<br clear="both">

<div dir="rtl">

## عن الأداة والكتاب

<a href="https://gulfcyber.3li.info/"><img src="about/books-ar.webp" width="360" align="left" alt="الكتابان واقفان جنبا إلى جنب، المرجع العربي في الأمام والكتاب الإنجليزي خلفه"></a>

فهرس للأدوات التي تشغل nmap في هذا الحساب، وفيه ما تطلبه كل أداة منه والأمر الذي تبدأ به.

الأداة من إعداد [علي العنزي](https://3li.info)، وهو مهندس وقيادي في أمن المعلومات يقود هندسة الأمن في إحدى كبرى المؤسسات المالية في الكويت، ويرأس لجانا لمخاطر الأمن السيبراني في القطاع المالي في الكويت والخليج العربي.

تستخدم معلومات الأداة في تحديث كتابه [«المرجع الخليجي الشامل في الأمن السيبراني»](https://gulfcyber.3li.info/).

يصحح سطر كل أداة كلما غيرت ما تطلبه من nmap، فيجد فصل الشبكات هنا مثالا على الفحص يعمل كما كتب.

- خيارات nmap مرتبة بحسب الغرض، من جرد الشبكة إلى التعرف على أجهزة المصانع (الفصل 7، أمن الشبكات)
- تمرين من طرفين، يفحص القارئ شبكته ثم يبحث عن أثر الفحص في حركتها (الفصل 14، مراقبة الأمن والعمليات الأمنية)

<br clear="both">

</div>
<!-- /about -->

## License

MIT, see [LICENSE](LICENSE).
