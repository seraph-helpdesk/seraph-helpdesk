# Seraph Helpdesk

**Open-source IT helpdesk and repair ticketing software for support and repair teams.**

Seraph Helpdesk is a customer support management system first built for IT support companies to manage and track support cases for retail shops and business clients. It runs in a web browser and works on desktop and mobile. You can download it free and host it yourself, or pay for managed hosting. It is made in Oxford, UK, by Computer Assistance and Wiseserve.

🌐 **Website:** https://seraphhelpdesk.com
⬇️ **Free download:** https://seraphhelpdesk.com/download/
📖 **Documentation:** https://seraphhelpdesk.com/documentation/

---

## Who it's for

- Computer repair shops
- MSPs and IT support companies
- Internal IT and support teams
- Teams that want a self-hosted, open-source helpdesk

## Features

| Area | What it does |
| --- | --- |
| Issue tracking | Log, assign, prioritise and monitor tickets in real time |
| Bookings | Repair, remote support and on-site jobs, each with notes, labour and parts |
| Client base management | Customer details, service history and communications in one place |
| Credit control | Overdue invoice monitoring, automated reminders and accounting integration |
| Stock control | Devices, spare parts, consumables and software licences |
| Business calendar | Shifts, visits and deadlines |
| Human resources | Staff details, roles, working hours and workloads |
| Statistics and reports | Ticket volume, response time, satisfaction and staff performance |
| Internal chat | Private, public and group messaging for your team |
| REST API | Connect Seraph to your CRM, ERP or website |
| Mobile app | Android app; iOS and Windows versions listed as coming soon |
| Customisable modules | Core modules plus optional add-ons and open-source libraries |

## Getting started

Seraph is available as a **VirtualBox image** (with the operating system and app already set up) or as a **Docker image**.

**VirtualBox:** install VirtualBox or VMware Workstation, download the Seraph VM, then use *File → Import Appliance* to import the `.ova` file. Start it, then browse to the VM's IP address.

**Docker** (needs Docker 20.10+, Docker Compose 2.0+, 4 GB RAM minimum with 8 GB recommended, and 10 GB free disk space):

```bash
cp .env.demo .env
docker-compose up -d
docker-compose exec app composer install
docker-compose exec app php artisan key:generate
docker-compose exec app php artisan migrate
docker-compose exec app php artisan db:seed
# then open https://localhost:8000
```

Change the default passwords as soon as you first log in. Full guides: https://seraphhelpdesk.com/documentation/

## Plans

| Plan | Price | Best for |
| --- | --- | --- |
| Basic | £0 / month | Self-hosting on your own infrastructure |
| Standard | £50 / month | Managed hosting, regular updates and data backups |
| Premium | £299 / month | Full technical support, customisation and priority service |

Details: https://seraphhelpdesk.com/pricing/

## Contact

- ✉️ info@seraphhelpdesk.com
- ☎️ 01865 451 177
- 📍 154 Oxford Road, Cowley, Oxford OX4 2EB, UK
- Request a demo or install help: https://seraphhelpdesk.com/contact-us/

Made by [Computer Assistance](https://computerassistance.co.uk) and [Wiseserve](https://wiseserve.net), Oxford.

<!-- [CONFIRM] Licence: the site says "fully open source" but does not name a licence (e.g. MIT, GPL-3.0, AGPL-3.0). Add a "License" section once decided. -->
<!-- [CONFIRM] Source code: no public source repository was found. If the code will be published, add a link here, e.g. https://github.com/<org>/seraph -->
