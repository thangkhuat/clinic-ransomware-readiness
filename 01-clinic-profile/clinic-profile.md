# Wattle Grove Hospital: Organisation Profile

> **Fictional organisation.** Wattle Grove Hospital, its staff, systems and network are invented for this portfolio project. Any resemblance to a real hospital is coincidental. No real patient or workplace data is used.

## Overview

| | |
|---|---|
| **Type** | Private day surgery hospital (no overnight stays) |
| **Location** | Fitzroy, Victoria |
| **Theatres** | 6 |
| **Specialties** | ENT, gynaecology, ophthalmology, plastics |
| **Activity** | ~50 cases a day (higher on ophthalmology-heavy days) |
| **Hours** | Mon–Fri, 7am–7pm; occasional Saturday lists |

Patients arrive, have their procedure, recover in PACU and go home the same day. The hospital's critical dependency is the **theatre schedule and patient charts**. If either is unavailable, lists are delayed or cancelled.

## People

About 85 employees (around 60 on shift on a typical day) plus visiting doctors.

| Group | Headcount |
|---|---|
| Theatre nurses (anaesthetic, scrub, scout) | 30 |
| PACU stage 1 and stage 2 / discharge | 15 |
| Admissions and pre-admission nurses | 6 |
| Management (Director of Nursing, NUMs, educator) | 5 |
| Reception, bookings and billing | 10 |
| CSSD (sterilising) technicians | 6 |
| Orderlies and theatre technicians | 6 |
| Cleaning and support | 6 |
| IT (in-house) | 1 |
| **Visiting surgeons and anaesthetists (VMOs, contractors)** | **~35 credentialed** |

## Access and identity

- Each employee has a **personal login** used on hospital PCs and in clinical apps.
- Staff are **standard users**: apps are pre-installed and staff can't install software.
- Any staff login can **search any patient by name** and view their full history.
- A **shared login** exists whose ID and password are widely known.
- VMOs who aren't registered with the hospital have no account and **use a staff member's login** when they need access.
- VMOs access systems **on site only**; there is no remote access for clinical staff.

## Systems

| System | Purpose | Hosting |
|---|---|---|
| **WattleBook** | Theatre bookings and list scheduling | Cloud (desktop app) |
| **WattleChart** | Patient charts, surgical details, past medical history | Cloud (desktop app) |
| **Microsoft 365** | Outlook email, documents | Cloud |

*WattleBook and WattleChart are fictional product names.*

## Devices

| Device | Count (approx.) | Notes |
|---|---|---|
| Hospital PCs (theatres, PACU, admissions, admin) | ~35 | **Windows 10**, which has been out of support since Oct 2025 |
| Anaesthetic machines | 6 | Network-connected; operating system kept up to date by the vendor's reps during regular service visits |
| Ophthalmology equipment | — | Specialist devices used on eye lists |
| Staff personal phones | — | Connect to staff Wi-Fi |

## Network

- One site network, **segmented**: clinical devices, hospital PCs and staff Wi-Fi are on separate segments of the same infrastructure.
- **Guest Wi-Fi** is separate from the staff network.
- Internet access is required for WattleBook, WattleChart and Microsoft 365.
![Wattle Grove Hospital network diagram](wattle-grove-network.png)

## IT support

- **1 in-house IT officer** for day-to-day support.
- An **outsourced IT provider** (managed service provider) handles servers, network and escalations, and **connects remotely**.

## Backups and downtime

- **Backups:** not documented. The practice manager isn't sure what is backed up, where, or whether a restore has ever been tested.
- **Downtime procedures:** paper backups exist, with printed theatre lists and paper charts.

## Known security gaps

These feed the risk register (`02-risk-register/`) and the Essential Eight assessment (`03-e8-gap-assessment/`).

| # | Gap | Why it matters |
|---|---|---|
| 1 | Hospital PCs run unsupported Windows 10 | No security updates, so known vulnerabilities stay open |
| 2 | Any staff login can view any patient's full history | No need-to-know access; risk of privacy breaches and snooping |
| 3 | Shared login with a widely known password | Actions can't be traced to a person; ex-staff may still know it |
| 4 | Unregistered VMOs use staff members' logins | Credential sharing; audit logs name the wrong person |
| 5 | Backups undocumented and restores untested | Ransomware recovery may fail when it matters most |
| 6 | Outsourced IT provider has remote access | Third-party (supply chain) access path into the network |
| 7 | Staff phones on the staff Wi-Fi | Unmanaged devices inside the network, even though segmented |
| 8 | Single internet link and firewall; theatre schedule and charts are cloud-only | An outage stops WattleBook and WattleChart, with the same effect on lists as ransomware |
