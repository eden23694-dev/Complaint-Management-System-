# Complaint Management System: Project Planning (WBS & Gantt Chart)

Software project planning for a **Complaint Management System (CMS)**, created with the [OpenPlan](https://openplan-xi.vercel.app/) online project management tool.

This repository contains the planning work for **Lab 11 (Work Breakdown Structure & Milestones)** and **Lab 12 (Gantt Chart & Scheduling)** of the SDA course.

---

## Project Overview

The Complaint Management System is a software system that lets users submit complaints, track their status, and lets administrators manage, assign, and escalate those complaints.

**Planned modules**
- User Registration and Login
- Submit Complaint
- View Complaint Status
- Admin Complaint Management
- Complaint Assignment and Escalation

**Project timeline:** 1 Dec 2026 to 22 Jan 2027

---

## Lab 11: Work Breakdown Structure (WBS)

The project is divided into five major phases, each broken into manageable activities.

| WBS | Phase / Activity |
| --- | --- |
| **1** | **Requirement Analysis** |
| 1.1 | Identify stakeholders |
| 1.2 | Gather functional requirements |
| 1.3 | Gather non-functional requirements |
| 1.4 | Prepare SRS document |
| 1.5 | M1: Requirements Approved |
| **2** | **System Design** |
| 2.1 | Use Case Diagram |
| 2.2 | Class Diagram |
| 2.3 | Database Design |
| 2.4 | User Interface Design |
| 2.5 | M2: Design Completed |
| **3** | **System Development** |
| 3.1 | User Registration and Login Module |
| 3.2 | Submit Complaint Module |
| 3.3 | View Complaint Status Module |
| 3.4 | Admin Complaint Management Module |
| 3.5 | Complaint Assignment and Escalation Module |
| 3.6 | M3: Development Completed |
| **4** | **System Testing** |
| 4.1 | Unit Testing |
| 4.2 | Integration Testing |
| 4.3 | System Testing |
| 4.4 | Bug Fixing |
| 4.5 | M4: Testing Completed |
| **5** | **Deployment** |
| 5.1 | Prepare Environment |
| 5.2 | Deploy Application |
| 5.3 | User Training |
| 5.4 | Final Documentation |
| 5.5 | M5: System Deployed |

**Total:** 31 work items (5 phases, 21 activities, 5 milestones)

### Milestones

| ID | Milestone | Achievement |
| --- | --- | --- |
| M1 | Requirements Approved | Requirement analysis completed |
| M2 | Design Completed | System and database design approved |
| M3 | Development Completed | All major modules developed |
| M4 | Testing Completed | Testing and bug fixing completed |
| M5 | System Deployed | Application successfully deployed |

---

## Lab 12: Gantt Chart and Schedule

The WBS from Lab 11 was converted into a time-based schedule with durations, start and finish dates, Finish-to-Start dependencies, milestones, critical path, and progress tracking.

| Phase | Duration | Start | Finish |
| --- | --- | --- | --- |
| Requirement Analysis | 6 days | 1 Dec 2026 | 8 Dec 2026 |
| System Design | 7 days | 9 Dec 2026 | 17 Dec 2026 |
| System Development | 13 days | 18 Dec 2026 | 5 Jan 2027 |
| System Testing | 8 days | 6 Jan 2027 | 15 Jan 2027 |
| Deployment | 5 days | 18 Jan 2027 | 22 Jan 2027 |

**Key points**
- All dependencies are **Finish-to-Start**.
- Database Design and User Interface Design run in parallel after System Design.
- Milestones are zero-duration tasks placed at the end of each phase.
- The critical path is highlighted in the Gantt chart.
- Progress was updated for early tasks (Requirement Analysis 100%, Database Design 75%, User Interface Design 50%).

---

## Repository Structure

```
.
├── README.md
├── LMS_Lab11_WBS.openplan          # Lab 11 project file (WBS)
├── LMS_Lab12_Gantt_Chart.openplan  # Lab 12 project file (Gantt chart)
├── images/
│   ├── wbs_chart.png               # Exported WBS diagram
│   └── gantt_chart.png             # Exported Gantt chart
└── reports/                        # Exported OpenPlan reports
```

> Rename files and folders to match what you actually upload.

---

## How to Open the Project

1. Open [OpenPlan](https://openplan-xi.vercel.app/) in Chrome, Edge, or Firefox.
2. Click **File**, then **Open**.
3. Select the `.openplan` file from this repository.

---

## Tools Used

- OpenPlan (online project planner with WBS, Gantt chart, and critical path)
- GitHub

---

## Author

- **Name:** _Eden Imran_
- **Roll No:** _Roll Number_020_
- **Course:** Software Design and Architecture (SDA)
- **Instructor:** _Miss Maryam_
- **University:** _University Name: Ziauddin_
