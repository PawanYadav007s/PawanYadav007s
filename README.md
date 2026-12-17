<div align="center">

<img src="assets/intro.svg" width="100%" alt="Hi, I’m Pawan Yadav — Python Developer · Industrial Automation Software">

IT Development Engineer at Rasco Industries · Pune, India

[View Python code](https://github.com/PawanYadav007s/rework_count_app/tree/main/src) &nbsp; · &nbsp; [Portfolio repository](https://github.com/PawanYadav007s/Portfolio_2025) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/pawan-yadav-42a16020a) &nbsp; · &nbsp; [Email](mailto:pawanyadav211191@gmail.com)

</div>

I build Python applications that connect factory equipment to the people who operate it. My software reads Siemens PLC signals, checks measurements against process limits, and stores results so quality teams can look up a part by serial number.

I also build web applications for purchasing, inventory, manufacturing, and engineering teams using Flask, FastAPI, and PostgreSQL.

## Languages and tools

**Programming and scripting**

![Python](https://img.shields.io/badge/Python-265E93?style=flat-square&logo=python&logoColor=white)
![C#](https://img.shields.io/badge/C%23-592C91?style=flat-square&logo=dotnet&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-224F74?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-2A68AB?style=flat-square&logo=typescript&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-006D9E?style=flat-square&logo=dart&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-295740?style=flat-square&logo=gnubash&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-275C9B?style=flat-square)

**Web development**

![HTML](https://img.shields.io/badge/HTML-BD3818?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-6434A6?style=flat-square&logo=css&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-00776E?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-343942?style=flat-square&logo=flask&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-6936C4?style=flat-square&logo=bootstrap&logoColor=white)

**Desktop, automation and infrastructure**

![PyQt6](https://img.shields.io/badge/PyQt6-237646?style=flat-square&logo=qt&logoColor=white)
![Siemens S7](https://img.shields.io/badge/Siemens%20S7-007276?style=flat-square&logo=siemens&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-315E85?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-1258AD?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-BF3D24?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-2F3A48?style=flat-square&logo=linux&logoColor=white)

## Featured code · Rework counter

When a machine reports a new rework count, how does it know the application has saved the record?

In my **Python and PyQt6** application, separate workers handle PLC communication and database writes. The database worker signals when a save completes. The application then tells the PLC worker to acknowledge the count. Operators can see the count, connection status, and recent events on the dashboard.

| Follow the signal | What to look for |
| --- | --- |
| [PLC worker](https://github.com/PawanYadav007s/rework_count_app/blob/main/src/workers/plc_worker.py) | Polling, heartbeat checks, reconnection, and acknowledgement |
| [Database worker](https://github.com/PawanYadav007s/rework_count_app/blob/main/src/workers/db_worker.py) | Queued writes and save results |
| [Main window](https://github.com/PawanYadav007s/rework_count_app/blob/main/src/views/main_window.py) | How Qt signals connect a completed save to the PLC acknowledgement |

## Selected projects

| Case study | What I built |
| --- | --- |
| [Seal press inspection](https://github.com/PawanYadav007s/seal-press-showcase) | A PyQt6 application that checks press force and probe readings, shows operators which cycles fail, and produces Excel and PDF reports. |
| [Rear axle assembly](https://github.com/PawanYadav007s/army-rear-axle-assembly-showcase) | A dashboard that reads Siemens S7-1200 data, flags failed bolt checks, and ties each assembly record to a serial number. |
| [RASCO DesignPulse](https://github.com/PawanYadav007s/rasco-monitoring-tool-showcase) | A C# Windows agent and FastAPI service that show workstation status and daily application usage without collecting screenshots or keystrokes. |
| [Enterprise ERP](https://github.com/PawanYadav007s/erp-system-demo) | A Flask and PostgreSQL application that connects sales orders, material availability, purchasing, and production through role-based approvals. |

These four case studies share system designs and workflows. Production code and customer records stay private.

<details>
<summary><strong>More technical skills</strong></summary>

- **Industrial software** — Siemens S7, python-snap7, PyQt6, background workers, Windows deployment
- **Backend and data** — Python, FastAPI, Flask, REST APIs, PostgreSQL, SQLAlchemy, Alembic
- **Interfaces and reporting** — JavaScript, Bootstrap, WebSockets, OpenPyXL, ReportLab
- **Development and operations** — Git, GitHub, Docker, Linux, PowerShell, LAN troubleshooting

</details>

## Experience and education

**IT Development Engineer · Rasco Industries**<br>
February 2025 – present · Pune, India

I develop and support production applications from the first operator workflow through deployment and troubleshooting. I also contributed to Material Tracker and RASCO Connect, two internal web applications.

**Freelance Software Developer**<br>
April 2024 – January 2025 · Remote

I built Python web applications and database workflows and contributed to AI model training and validation on Outlier.

**B.E. in Computer Engineering** · Savitribai Phule Pune University · 2022 · CGPA 8.59/10

## GitHub contributions

[![Pawan Yadav’s GitHub contributions, current streak and longest streak](https://streak-stats.demolab.com/?user=PawanYadav007s&theme=github-dark-blue&hide_border=true&background=0D1C2B&ring=63E3D4&fire=FFBA68&currStreakLabel=63E3D4)](https://github.com/PawanYadav007s#js-contribution-activity)

[Issues](https://github.com/search?q=author%3APawanYadav007s+is%3Aissue&type=issues) · [Pull requests](https://github.com/search?q=author%3APawanYadav007s+is%3Apr&type=pullrequests) · [Code reviews](https://github.com/search?q=reviewed-by%3APawanYadav007s+is%3Apr+-author%3APawanYadav007s&type=pullrequests)

---

Interested in discussing a **Python development or industrial automation role**? [Email me](mailto:pawanyadav211191@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/pawan-yadav-42a16020a).
