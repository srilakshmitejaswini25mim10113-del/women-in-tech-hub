# Women in Tech Learning & Mentorship Hub

GDG on Campus, VIT Bhopal University – Women Techmakers task round (Technical Domain)

A beginner-friendly web app where students choose their interests, find learning resources and workshops, filter mentors, send mentorship requests and track their status. Organisers review requests, update statuses and see anonymous feedback.

## Demo
- Live demo: <paste your shared artifact link or GitHub Pages link>
- Screen recording: <paste link>

## Setup
No build step and no dependencies. Open `index.html` in any modern browser.
Optional: host it free with GitHub Pages (Settings → Pages → deploy from `main`).

## Features (mapped to the task)
1. **Learner onboarding:** interests, experience level and goals give ranked resources with a "why this" reason.
2. **Mentor directory:** 6 sample mentors, filters (skill, level, day) and a request form.
3. **Learning opportunities:** 9 curated sample entries, many beginner-friendly, with filters.
4. **Community participation:** organiser dashboard for reviewing requests and updating status (Pending, Accepted, Scheduled, Completed, Declined). Optional anonymous feedback after completed sessions. Requests, statuses and feedback persist via `localStorage`.
5. **Accessibility and inclusion:** skip link, labelled inputs, keyboard navigation, visible focus, light/dark high-contrast themes, live status messages, responsive layout. No name, email, phone or login is collected, and requests can use a nickname.

## Sample data
Mentors, resources and two sample requests plus one feedback entry are defined at the top of the script in `index.html` (`RES`, `MEN`, `seed()`). All data is fictional. Use "Reset demo data" on the Organiser page to restore it.

## Test cases (manual)
| # | Steps | Expected |
|---|-------|----------|
| 1 | Start here → Web + Beginner + Learn the basics → Show my resources | Ranked suggestions with reasons |
| 2 | Resources → Level: Beginner | Only beginner-suitable entries |
| 3 | Mentors → Skill: Security | Only Divya M. and Nandini T. |
| 4 | Request Farah A. → send | Redirects to My requests, status Pending |
| 5 | Organiser → set that request to Completed → Save | Status updated and counts change |
| 6 | Refresh the page | Request and status are still there |
| 7 | My requests → send feedback | Appears on Organiser as anonymous feedback |
| 8 | Use Tab/Shift+Tab/Enter/Esc only | All features usable by keyboard |

## Barriers addressed
- **"I don't know where to start":** three-step onboarding turns choices into a short ranked list.
- **Fear of judgement:** beginner-tagged content, peer mentors, a study circle, nickname-only requests.
- **Privacy worries:** no personal data collected, and feedback is not linked to requests.
- **Access and time:** free resources, evening and weekend slots, phone-friendly and keyboard-friendly.

## Campus rollout plan (4 weeks)
- **Week 1:** recruit 6–8 mentors (alumnae, seniors, GDG leads) and brief them on a 30-minute session format.
- **Week 2:** launch via QR code at orientation, the women's club and hostel notice boards. Run a "First Steps in Python" workshop.
- **Week 3:** the organiser reviews requests every 48 hours and aims to confirm each within 3 days.
- **Week 4:** review anonymous feedback, fix gaps and share a short impact summary.

## Limitations and future work
- Organiser page has no login in this demo (production would add organiser authentication).
- Data lives in the browser only. A backend (e.g. Firebase) would allow shared requests across devices.

## Acknowledgements
Hand-written HTML, CSS and JavaScript, no external libraries. Built with assistance from Claude (Anthropic). All mentors, resources and requests are fictional samples.
