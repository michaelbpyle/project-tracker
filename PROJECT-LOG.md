# Project Tracker Dashboard

**Project Owner:** mbp03c
**Created:** 2025-12-31
**Last Updated:** 2025-12-31
**Status:** Planning

---

## Goal

Create a web-based dashboard to visualize project progress across all projects in `I:\Projects`. The dashboard will:

1. Parse `running-projects.md` and individual PROJECT-LOG files
2. Display project status, completion percentages, and recent activity
3. Provide at-a-glance view of all active work
4. Host on TrueNAS VM `dashdaddy`

---

## Architecture

### Hosting
- **VM:** dashdaddy (TrueNAS VM at 10.0.10.11)
- **Framework:** R Shiny (consistent with other dashboards)
- **Data Source:** Parse markdown files from NAS share

### Data Flow
```
I:\Projects\running-projects.md ──┐
I:\Projects\*\*\PROJECT-LOG.md ───┼──> R Parser ──> Shiny Dashboard
I:\Projects\*\*\PROJECT_LOG.md ───┘
```

### Key Features
- Project cards with status indicators (Complete, In Progress, Blocked, Needs Log)
- Progress bars based on checkbox completion (count [x] vs [ ])
- Category grouping (CAD, Data, Media, Microcontrollers, Networking, etc.)
- Last updated timestamps
- Click-through to view full project details
- Search/filter functionality

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| Backend | R + Shiny |
| Frontend | Shiny UI + bslib (Bootstrap 5) |
| Parsing | R markdown/text parsing |
| Hosting | dashdaddy VM on TrueNAS |
| Data | NAS-mounted project files |

---

## To-Do

### Phase 1: Infrastructure
- [x] Verify dashdaddy VM exists and is accessible - **2026-02-12** (confirmed running, SSH works)
- [x] Install R and Shiny Server on dashdaddy - **2026-01-11** (installed for dummy-campaign)
- [ ] Mount NAS Projects share to dashdaddy
- [ ] Create project directory structure

### Phase 2: Parser Development
- [ ] Write R function to parse running-projects.md
- [ ] Extract project names, paths, goals, checkboxes
- [ ] Calculate completion percentages
- [ ] Parse individual PROJECT-LOG files for additional metadata
- [ ] Handle different log naming conventions (PROJECT-LOG.md, PROJECT_LOG.md, project-log.md)

### Phase 3: Dashboard UI
- [ ] Create Shiny app structure (app.R or ui.R/server.R)
- [ ] Design project card component
- [ ] Implement category tabs/filters
- [ ] Add search functionality
- [ ] Create detail view for individual projects
- [ ] Style with bslib theme

### Phase 4: Deployment
- [ ] Configure Shiny Server on dashdaddy
- [ ] Set up systemd service for auto-start
- [ ] Configure firewall rules
- [ ] Test access from network devices
- [ ] Add to Pi-hole DNS (project-tracker.pyle.home)

### Phase 5: Enhancements (Future)
- [ ] Auto-refresh on file changes (inotify)
- [ ] Historical tracking (git log integration)
- [ ] Project creation wizard
- [ ] Mobile-responsive layout
- [ ] Export to PDF report

---

## Reference: Similar Projects

- **Coinbase Dashboard** (`Data/coinbase-dash/`) - R Shiny with live data refresh
- **Sign Tracker** (`Data/gaudin-campaign/`) - R Shiny with Leaflet maps
- **Kodi Database** (`Media/kodi-database/`) - Python scripts for data management

---

## Notes

### 2025-12-31: Project Created
- Created project directory and initial PROJECT-LOG
- Goal: centralized dashboard for tracking all project progress
- Will host on dashdaddy VM (TrueNAS VM)
- R Shiny chosen for consistency with other dashboard projects

---

## Session Log

### Session 2: 2026-02-12 - Repository Setup
**Status:** Blocked → Planning (VM network issue resolved)

**Updates:**
- DashDaddy VM is now accessible and running (network issue resolved in Jan 2026 via Cloudflare Tunnel)
- R and Shiny Server already installed (used by dummy-campaign and pyle-golf)
- Initialized git repo, pushed to https://github.com/michaelbpyle/project-tracker
- Remaining blocker: NAS Projects share not yet mounted to dashdaddy

---

### Session 1: 2025-12-31 - Project Initialization
**Status:** Planning → Blocked (VM network issue)

**Context:**
- User requested project tracker dashboard during Pyle-Ativ setup session
- Full project census completed, identified 20+ active projects
- Need centralized view of project status

**Work Completed:**
- Created PROJECT-LOG.md with full project plan
- Added project to running-projects.md

**dashdaddy VM Investigation:**
- VM exists and is RUNNING on TrueNAS (QEMU process 11009)
- Resources: 8 GB RAM, 16 vCPUs, autostart enabled
- MAC: `00:a0:98:3a:12:e7` on macvtap0 (bridged to enp1s0f1)
- SPICE console: http://10.0.3.3:5901/spice.html (password: `guild!12`)

**Problem:** VM not visible on network
- MAC not in ARP/neighbor tables on TrueNAS or other hosts
- nmap scan of 10.0.0.0/20 didn't find the MAC
- QEMU guest agent configured but not responding
- Serial console not responding

**Root Cause (suspected):**
- Guest OS not booted, or
- Network not configured inside guest, or
- Guest OS crashed/stuck

**Next Steps:**
1. Access SPICE console to diagnose guest OS state
2. Configure network inside guest if needed (DHCP or static)
3. Install qemu-guest-agent if not present
4. Once network working, verify R/Shiny installation
