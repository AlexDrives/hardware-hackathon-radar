<div align="center">

<img src="assets/banner.svg" alt="Hardware Hackathon Radar" width="100%" />

# Hardware Hackathon Radar

**A public, source-linked tracker for hardware, robotics, and physical-computing events.**

[![Last verified](https://img.shields.io/badge/Last_verified-2026--12--16-16A085?style=flat-square)](data/hackathons.json)
[![Events](https://img.shields.io/badge/Events-33-2563EB?style=flat-square)](data/hackathons.json)
[![Validation](https://img.shields.io/badge/Data-validated-7C3AED?style=flat-square)](scripts/validate_data.py)
[![License: MIT](https://img.shields.io/badge/License-MIT-444444?style=flat-square)](LICENSE)

[Current opportunities](#current-opportunities) · [Eligibility notes](#eligibility-notes) · [Past-event references](#past-event-references) · [How to contribute](#contributing)

</div>

---

The radar tracks public event facts, including dates, registration windows, format, eligibility, required hardware, and official links. The canonical dataset is [`data/hackathons.json`](data/hackathons.json). Event status is time-sensitive, so each record includes a verification date and factual caveats.

## Current opportunities

Dates below are sorted by the next published deadline or event date. “Open” means the organizer page showed an active application or submission path on the verification date. Check the official page before making travel plans.

| Deadline or event | Opportunity | Format | Eligibility and hardware notes |
| --- | --- | --- | --- |
| Dec 18, 2026 | [AI Hardware Design League 2027](https://csm.arizona.edu/AIHDL) | Online league | Free for students worldwide. Verilog and FPGA design. |
| Dec 20, 2026 | [Singapore AUV Challenge](https://sauvc.org/) | In person | International teams. Requires a working autonomous underwater vehicle and a qualification video. |
| Dec 21, 2026 | [World Robot League · RoboRAVE Korea Open](https://worldrobotleague.net/) | In person | International robot competition. Age divisions and equipment requirements vary by event. |
| Dec 22, 2026 | [Robotics’ First Exam](https://roboticsfirstexam.com/apply) | Hybrid | Solo or teams up to four. Remote submissions can be run on event robots. |
| Dec 30, 2026 | [RoboSG! 2027 Embodied AI Challenge](https://nrp.gov.sg/SGEAIchallenge/) | Online simulation + onsite final | Individual and independent teams may register interest. Finalists receive Galbot hardware. |
| Jan 2, 2027 | [YAI Singapore Youth AI Hackathon](https://yai.sg/) | Online + onsite demo | Students worldwide, ages 7–24. Robotics and smart-device track. |
| Jan 10, 2027 | [Hackster Junk Drawer Competition](https://www.hackster.io/contests/junkdrawer26) | Online contest | Age 18+. China is not on the rules’ excluded-country list. Requires a documented physical project. |
| Jan 10, 2027 | [Emotion in Motion](https://www.hackster.io/contests/emotion-in-motion) | Online contest | Arduino UNO R4 WiFi required. Free-board requests close this day. |
| Jan 16–17, 2027 | [Hack&Roll](https://hacknroll.nushackers.org/) | In person, Singapore | International students may apply. Free for admitted hackers. Application opening soon. |
| Jan 22–24, 2027 | [Robotics’ First Exam](https://roboticsfirstexam.com/) | In person, San Francisco | Robotics tracks include arms, humanoids, quadrupeds, drones, and multi-robot systems. |
| Jan 29–31, 2027 | [Global Game Jam · Singapore](https://globalgamejam.org/jam-sites/2027/ggj-singapore-2027) | Hybrid | Worldwide jam with online participation. Hardware games and alternative controllers are welcome. |
| Jan 30, 2027 | [UTRA Hack Days](https://hackathon.utra.ca/) | In person, Toronto | International university and high-school students are welcome. Application portal and FAQ currently differ on opening status. |
| Jan 31, 2027 | [Tindie AI Hardware Creative Challenge](https://www.tindie.com/campaigns/ai-hardware-2026/) | Online contest | Open worldwide. Requires a working physical AI prototype and substantial new work. |
| Feb 12–14, 2027 | [TreeHacks](https://treehacks.com/) | In person, Stanford | Global undergraduate and graduate applicants. AI Edge track; travel support has regional limits. |
| Feb 13–14, 2027 | [MakeUofT](https://makeuoft.ca/) | In person, Toronto | Post-secondary students aged 17+. Hardware lending and mentors. International eligibility is not explicit. |
| Feb 19–21, 2027 | [World Robot League · RoboRAVE Korea Open](https://worldrobotleague.net/) | In person, South Korea | International registration. Paid robot competition with visa invitation letters. |
| Mar 13–14, 2027 | [HackLab AI × Robotics #3](https://luma.com/raz2cujk) | In person, Berlin | Applications open; companies bring robotics hardware. Nationality rules are not published. |
| Apr 25, 2027 | [Sustain the System](https://www.hackster.io/contests/sustain-the-system) | Online contest | nRF54LM20 DK and Bluetooth required. China is not on the rules’ excluded-country list. |
| May 13–14, 2027 | [HackLab × GEIA Physical AI Hackathon](https://luma.com/n1lwraai) | In person, Munich | Applications open; companies bring physical-AI hardware. Nationality rules are not published. |
| Jun 27, 2027 | [Emotion in Motion](https://www.hackster.io/contests/emotion-in-motion) | Online contest | Arduino UNO R4 WiFi required. China is not on the rules’ excluded-country list. |

The full dataset includes past events and additional eligibility notes. A contest deadline, an event date, and a hardware-kit request deadline are distinct fields and may fall on different days.

## Eligibility notes

- **Autodesk University 2027 Product** and **Infineon Boss Battle** have active contest pages, but their rules exclude mainland China. They are not eligible opportunities for participants applying from mainland China. [Autodesk rules](https://www.hackster.io/contests/autodesk-university-2027-product/rules) · [Infineon rules](https://www.hackster.io/contests/infineon-boss-battle/rules)
- **MakeUofT**, **MIT CSAIL AI-Augmented Maker Hackathon**, and the two **HackLab** events do not state international eligibility on the event pages reviewed. Verify eligibility with organizers before booking travel.
- **MIT Reality Hack 2027** has not been announced on the official site. The dataset records the completed 2026 edition and does not infer a future date. [Official site](https://www.realityhackatmit.com/)

## Past-event references

These public retrospectives analyze organizer requirements and publicly released third-party projects. They do not contain unpublished team proposals.

| Reference | Coverage |
| --- | --- |
| [`docs/d-robotics-2026.md`](docs/d-robotics-2026.md) | 2026 D-Robotics event facts, available hardware, and deployment constraints |
| [`docs/makemit-and-benchmarks.md`](docs/makemit-and-benchmarks.md) | Public MakeMIT projects and hardware-hackathon engineering patterns |

For a broad archive of public submissions, see [Hardware Hackathon Works](https://github.com/YixiaJack/hardware-hackathon-works). It indexes projects and past editions, rather than current registration status.

## Data and verification

The JSON dataset is the source of truth. The README table is a curated view of events with current or upcoming application windows.

- `open` — the organizer shows an active registration or submission path.
- `opening_soon` — the organizer announces a future opening, but applications are not open.
- `interest_only` — only an interest form or mailing-list signup is available.
- `unverified` — the event exists, but a key detail such as eligibility or application status is unresolved.
- `closed` — applications or submissions have closed while the event may still be upcoming.
- `ended` — the event cycle has finished.

We prefer organizer pages and official rules. If those are unavailable, the dataset says what could not be verified instead of filling gaps by inference.

## Contributing

Add or update an event in [`data/hackathons.json`](data/hackathons.json), then update this README table if its application window is current. Every date, prize, eligibility rule, and hardware claim should link to an official source or be marked unverified.

To protect contributors and teams, this public repository accepts public event information and public third-party project references only. Do not add unpublished project concepts, private application drafts, personal information, private repository links, credentials, or non-public sponsor details.

Run the zero-dependency data validator before submitting a change:

```bash
python scripts/validate_data.py
```

Use the [event submission issue](../../issues/new?template=add-hackathon.yml) or the [status update issue](../../issues/new?template=update-status.yml) to propose a change.

---

<div align="center"><sub>Maintained for builders who bring AI beyond the screen · MIT License</sub></div>
