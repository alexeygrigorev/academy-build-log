# An Academy LMS Around Zoom

28 November 2026. Research and proposed design for [DataTalksClub Academy](https://datatalks.club/academy/).

I chose to keep video in [Zoom](https://www.zoom.com/en/products/virtual-meetings/) and build a small LMS around it. I compared adding an Academy app to the public community site, running another site with [Community Base](https://github.com/DataTalksClub/community-base), and starting without the package.

I prefer an independent Academy application with Community Base. We reuse accounts, curriculum and staff tools while keeping learner records in a separate database. The package's [architecture](https://github.com/DataTalksClub/community-base/blob/main/docs/02-architecture.md) already describes independent installations. I want to prove it with one lesson first.

## Reuse the Foundation

I inspected Community Base at commit `5c7aefc526fd4994af855d20a3301f66f8901556`, with declared version 0.5.41. It uses Python 3.13 or later and Django 6.0, with allauth for authentication. Its [project configuration](https://github.com/DataTalksClub/community-base/blob/5c7aefc526fd4994af855d20a3301f66f8901556/pyproject.toml) gives the dependency constraints.

| Need | Starting point | Academy work |
|---|---|---|
| Student login and dashboard | Email-first accounts, profiles, enrollment and unit progress | Show today's lessons, own attendance, messages and authorised recordings |
| Schedule | Events with times, timezones and calendar routes | Add delivered lesson blocks, breaks and assigned teachers |
| Personal Zoom join link | Meeting creation and one shared event join URL | Register each learner with Zoom and protect their individual link |
| Teacher presence dashboard | Staff pages and basic event attendance fields | Read verified join/leave events, show stale data, reconcile reports |
| Call-teacher queue | Zoom's room controls and help requests | Add a persistent queue with acknowledgement and resolution |
| Announcements and messages | Mail transport, jobs and notifications | Add cohort announcements and private teacher-student threads |
| Recording choice | Onboarding and privacy-notice components | Store recording consent/refusal/withdrawal separately and support an equivalent unrecorded path |
| Recording and transcript | Event recording/transcript fields and processing hooks | Import Zoom completion status, review files and restrict access |
| Klassenbuch and absence days | Courses, events and staff audit hooks | Add evidence, corrections, teacher confirmation, monthly records and PDF exports |
| Agent hints | Jobs and notification tools | Add dismissible hints without changing attendance or grades |

The package includes curriculum and coursework, but event registration isn't an AZAV attendance record. Its Zoom client creates, updates and deletes meetings, but we need new registrant and reporting flows. Its [events documentation](https://github.com/DataTalksClub/community-base/blob/5c7aefc526fd4994af855d20a3301f66f8901556/community_base/events/README.md) describes the available hooks. Before building, we need a fresh-database rehearsal of the supported release, including its migration and account setup.

## Teaching Records

I propose these relationships:

- A course has cohorts and enrollments. A lesson delivers reusable course material on a particular day.
- Each lesson has timed blocks for input, lab, studio or review. Breaks sit outside billed blocks. We retain planned and actual teaching times.
- A Zoom session belongs to a lesson. Each enrolled student has a provider registration and a protected personal join link. A restarted meeting can produce another session instance.
- We keep join/leave evidence and identity mappings separate from the attendance decision. Reconnects and multiple devices produce intervals, then we combine overlaps and compare them with teaching blocks.
- The teacher confirms attendance, absence reasons, content, accompaniment and learning checks. Corrections create another revision rather than changing a confirmed day silently.
- A Klassenbuch export refers to fixed revisions. A monthly absence export uses confirmed records and the agreed reporting rules.

Zoom documents [registrant creation, participant reports and meeting instances](https://developers.zoom.us/docs/api/meetings/). For the proposed import, we request registrant IDs in participant reports and read every page. We resolve unclear identities before confirmation because names alone aren't enough.

We follow the [webhook guide](https://developers.zoom.us/docs/api/webhooks/) to validate signatures and acknowledge events for provisional presence. After the meeting, we reconcile against participant reports. If webhooks stop arriving, the teacher sees stale or unknown status instead of an automatic absence.

The teacher also records real rounds, help and learning checks. Under the [Beirat recommendations](https://www.arbeitsagentur.de/datei/dok_ba032840.pdf), students working through material still need active accompaniment during billed teaching. Being reachable only when someone asks isn't enough. An agent may suggest where to look, but it can't supply that accompaniment.

## Recording and Privacy

Zoom's [breakout documentation](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0062540) says cloud recording captures the main meeting, not breakout rooms. The initial design doesn't promise transcripts for every room.

We keep attendance evidence separate from lesson replays. Before recording participants, we need a clear notice, a suitable legal basis and a workable opt-out. Students who decline still need the same live teaching and help. A teacher-only demo or pauses for participant questions may be easier to operate than removing one speaker from a mixed recording.

We also need separate access and retention rules for attendance, private messages, recordings and sensitive absence documents. A student sees their own attendance and authorised lesson material. We restrict teachers to their assigned cohorts and keep private absence reasons hidden from classmates.

In each PDF, we include the teaching blocks with their teacher, content and method. We also include confirmed participation, exceptions, the confirmation timestamp and the revision number. The [monthly reporting provision](https://www.gesetze-im-internet.de/sgb_3/__318.html) covers absence days and reasons. An audit PDF doesn't automatically replace the required reporting form.

## Proposed Phases

I estimated the work for one experienced Django engineer, including focused checks and rehearsal. External review can add calendar time.

| Phase | Deliverable | Days |
|---|---|---:|
| Foundations | Fresh install, access rules, Zoom identity/report rehearsal, mail and job contracts | 3-5 |
| First lesson | Login, schedule, individual join link, report import and teacher confirmation | 5-7 |
| Teaching support | Provisional presence, stale-state handling and help queue | 7-10 |
| Audit records | Blocks, absence review, Klassenbuch revisions, monthly preview and PDFs | 7-10 |
| Communication and replays | Announcements, private messages, email notices, recording choice and restricted lesson replays | 5-7 |
| Rehearsal and recovery | Permission checks, retries, backup restore and a full teaching day | 5-8 |
| Optional hints | Dropped-connection and waiting-help hints with human review | 3-5 |

The core pilot adds up to 32-47 engineer-days. Optional hints add 3-5 engineer-days, and we need to prove the personal join link and report mapping first, with students reconnecting and using multiple devices.

For hosting, I propose an independent containerised Django application and PostgreSQL database, TLS, private export storage and tested backups. We keep video in Zoom and use the package's durable jobs and email interfaces without copying a consumer site's application.

Before a real cohort, we need agreement on attendance thresholds and partial days, including technical outages. We also need to settle teacher confirmation, retention and recording withdrawal, along with the monthly forms. We also need the delivery concept to describe active accompaniment and learning checks. Those decisions determine what we build.
