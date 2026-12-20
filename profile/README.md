<h1 align="center">Information Management Group</h1>

<p align="center">
  We are the student group that builds and runs the software IIT Roorkee depends on: its intranet, its website and the technology behind campus life.
</p>

<p align="center">
  <a href="https://hello.channeli.in"><img src="https://img.shields.io/badge/Website-hello.channeli.in-22304a?style=flat-square" alt="Website: hello.channeli.in"></a>
  <a href="https://channeli.in"><img src="https://img.shields.io/badge/Intranet-channeli.in-22304a?style=flat-square" alt="Intranet: channeli.in"></a>
  <a href="https://iitr.ac.in"><img src="https://img.shields.io/badge/Institute-iitr.ac.in-22304a?style=flat-square" alt="Institute: iitr.ac.in"></a>
  <a href="mailto:img@iitr.ac.in"><img src="https://img.shields.io/badge/Email-img%40iitr.ac.in-22304a?style=flat-square" alt="Email: img@iitr.ac.in"></a>
</p>

---

## What the campus runs on

Thousands of people at IIT Roorkee rely on these every day, so we build them to stay up.

| App | Why it matters | Link |
| :---: | --- | --- |
| <img src="https://raw.githubusercontent.com/IMGIITRoorkee/placement-flutter/master/assets/channeliLogo.png" width="40" height="40" alt=""><br>**Channel i** | The official intranet of IIT Roorkee and the front door for students, faculty and staff. The institute's everyday services run through it. | [Open](https://channeli.in) |
| <img src="https://raw.githubusercontent.com/IMGIITRoorkee/.github/master/profile/assets/chakra.svg" width="40" height="40" alt=""><br>**Chakra** | The system behind [iitr.ac.in](https://iitr.ac.in), the institute's public face to the world. Every department and centre publishes through it. | [Open](https://chakra.channeli.in) |
| <img src="https://raw.githubusercontent.com/IMGIITRoorkee/omniport-app-noticeboard/master/static/assets/logo.svg" width="40" height="40" alt=""><br>**Noticeboard** | Where official notices reach the campus: academics, deadlines, hostels and placements. A missed notice can cost a student dearly. | [Open](https://channeli.in/noticeboard) |
| <img src="https://raw.githubusercontent.com/IMGIITRoorkee/placement-flutter/master/assets/applogo256.png" width="40" height="40" alt=""><br>**Placement and Internship** | Runs the placement and internship season for students, companies and administrators. Careers depend on it working on the day. | [Open](https://channeli.in/placement_and_internship) |
| <img src="https://raw.githubusercontent.com/IMGIITRoorkee/omniport-app-student-profile/master/static/assets/logo.svg" width="40" height="40" alt=""><br>**SHP** | Every student's official profile page: the institute's record of who they are and what they have done. | [Open](https://channeli.in/student_profile) |
| <img src="https://raw.githubusercontent.com/IMGIITRoorkee/.github/master/profile/assets/people-search.svg" width="40" height="40" alt=""><br>**People Search** | The campus directory: finds anyone in the institute in seconds. | [Open](https://channeli.in/people_search) |
| <img src="https://raw.githubusercontent.com/IMGIITRoorkee/omniport-app-faculty-profile/master/static/assets/logo.svg" width="40" height="40" alt=""><br>**FacApp** | Official profile pages for faculty, the face of the institute's teaching and research. | [Open](https://channeli.in/faculty_profile) |
| <img src="https://raw.githubusercontent.com/IMGIITRoorkee/omniport-app-bhawan-app/master/static/assets/logo.svg" width="40" height="40" alt=""><br>**Bhawan App** | Manages information about the hostels that students live in. | [Open](https://channeli.in/bhawan_app) |

## Omniport: the platform underneath

Channel i and its apps are built on Omniport, our open-source portal platform, made to work for any educational institute.
Read the [Omniport documentation](https://omniport.readthedocs.io/).

| Repository | What it is |
| --- | --- |
| [omniport-backend](https://github.com/IMGIITRoorkee/omniport-backend) | The Django backend and the core of the platform |
| [omniport-frontend](https://github.com/IMGIITRoorkee/omniport-frontend) | The React frontend |
| [omniport-docker](https://github.com/IMGIITRoorkee/omniport-docker) | Dockerised setup, the place to start |
| [omniport-shell](https://github.com/IMGIITRoorkee/omniport-shell) | Customisations for IIT Roorkee |
| [omniport-frontend-formula-one](https://github.com/IMGIITRoorkee/omniport-frontend-formula-one) | The design language and UI components |
| [omniport-docs](https://github.com/IMGIITRoorkee/omniport-docs) | Documentation |

## Omniport OAuth: sign in with Channel i

Any app built for the campus can let people sign in with their Channel i account, using OAuth 2.0.
No new passwords, and each app gets only the information the user agrees to share.

1. [Register your app](https://channeli.in/developer/add) and note its client ID and secret.
2. Wait for the institute to approve it.
3. Send users to `https://channeli.in/oauth/authorise` to sign in and give consent.

[Read the OAuth guide](https://omniport.readthedocs.io/en/latest/how_to/use_oauth2.html)

## Chakra: the engine of iitr.ac.in

Chakra is our content management system. Departments and centres build pages from ready-made components, and Chakra publishes them as static HTML.

| Repository | What it is |
| --- | --- |
| [chakra-docker](https://github.com/IMGIITRoorkee/chakra-docker) | The local setup guide and Docker stack, the place to start |
| [chakra-frontend](https://github.com/IMGIITRoorkee/chakra-frontend) | The Next.js editor where pages are composed |
| [chakra-backend](https://github.com/IMGIITRoorkee/chakra-backend) | The Django API: permissions, file management and publishing |
| [chakra-core](https://github.com/IMGIITRoorkee/chakra-core) | The Scala transpiler that turns a page's XML into HTML |
| [chakra-library](https://github.com/IMGIITRoorkee/chakra-library) | HTML, CSS and JS of the institute's UI kit |

## Contributing

Pick a repository, read its README and open an issue or a pull request.

The Chakra repositories are taking part in MergeFest 2026: look for issues labelled `easy`, `medium` or `hard`, and read the repository's CONTRIBUTING guide to claim one.
