<div align="center">

<img src="assets/banner.svg" alt="Hardware Hackathon Radar" width="100%" />

# Hardware Hackathon Radar · 全球硬件赛事雷达

**A source-linked tracker for hardware, robotics, and physical-computing events.**
**追踪硬件、机器人与实体计算赛事，关键信息均链接至官方来源。**

[![Last verified](https://img.shields.io/badge/Last_verified-2026--12--26-16A085?style=flat-square)](data/hackathons.json)
[![Events](https://img.shields.io/badge/Events-52-2563EB?style=flat-square)](data/hackathons.json)
[![Data validation](https://img.shields.io/badge/Data-validated-7C3AED?style=flat-square)](scripts/validate_data.py)
[![License: MIT](https://img.shields.io/badge/License-MIT-444444?style=flat-square)](LICENSE)

[Opportunities / 当前机会](#current-opportunities--当前机会) · [Eligibility / 报名资格](#eligibility-notes--资格说明) · [References / 案例资料](#past-event-references--往届案例) · [Contribute / 参与维护](#contributing--参与维护)

</div>

---

This radar tracks public event facts, including dates, registration windows, format, eligibility, hardware requirements, and official links. [`data/hackathons.json`](data/hackathons.json) is the canonical dataset. Each record has its own verification date and factual caveats.

本仓库收录公开赛事信息，包括时间、报名窗口、形式、资格、硬件要求和官方链接。规范化数据以 [`data/hackathons.json`](data/hackathons.json) 为准，每条记录均包含独立核验日期和事实说明。

## Current opportunities · 当前机会

**[Browse the bilingual radar · 浏览中英双语赛事雷达](https://alexdrives.github.io/hardware-hackathon-radar/)**

Filter by travel support, format, region or status. Save a shortlist on this device. Exact times below use UTC+8. Date-only deadlines follow the organizer’s calendar. This snapshot includes project submissions as well as applications.

可按差旅、形式、地区和状态筛选。本机收藏不会上传。以下精确时间均为北京时间，仅标日期的以主办方当地日期为准。报名与交作品截止分别标注。

| Event · 活动 | Deadline · 节点 | Travel · 差旅 |
| --- | --- | --- |
| [BoilerMake XIV](https://boilermake.org/) | Apply 报名 2026-12-28 13:00 | [Self-funded 自理](https://boilermake.org/) |
| [BK7258 Maker Challenge](https://oshwhub.com/activities/bk7258) | Submit 投稿 2026-12-31 | Online 线上 |
| [MIT Reality Hack 2027](https://www.realityhackatmit.com/) | Apply 报名 2026-12-31 12:59 | [Conditional 资助申请](https://www.realityhackatmit.com/faqs) |
| [YAI Singapore 2027](https://yai.sg/) | Apply 报名 2027-01-02 23:59 / Submit 投稿 2027-01-09 23:59 | [Self-funded 自理](https://yai.sg/faq/) |
| [Infineon Boss Battle](https://www.hackster.io/contests/infineon-boss-battle) | Submit 投稿 2027-01-04 15:59 | Online 线上 |
| [Emotion in Motion](https://www.hackster.io/contests/emotion-in-motion) | Board 申请板卡 2027-01-11 15:59 / Submit 投稿 2027-06-28 14:59 | Online 线上 |
| [Junk Drawer Competition](https://www.hackster.io/contests/junkdrawer26) | Submit 投稿 2027-01-11 15:59 | Online 线上 |
| [HackIllinois 2027](https://hackillinois.org/) | Priority 优先 2027-01-15 / Apply 报名 2027-01-29 | [Capped 限额补贴](https://hackillinois.org/travel) |
| [JLCEDA Desktop AI](https://oshwhub.com/activities/desktop) | Submit 投稿 2027-01-15 | Online 线上 |
| [Hacklytics 2027](https://hacklytics.io/) | Apply 报名 2027-01-20 | [Meals 食宿信息](https://hacklytics.io/) |
| [MakeUofT 2027](https://makeuoft.ca/) | Apply 报名 2027-01-22 12:59 | Unconfirmed 待核实 |
| [Tindie AI Hardware](https://www.tindie.com/campaigns/ai-hardware-2026/) | Submit 投稿 2027-02-01 15:59 | Online 线上 |
| [JLCEDA AI Hardware Tools](https://oshwhub.com/activities/ai-hardware-tool-ecosystem) | Submit 投稿 2027-02-12 | [Award ceremony 仅领奖](https://oshwhub.com/activities/ai-hardware-tool-ecosystem) |
| [JLCEDA New Year PCB](https://oshwhub.com/activities/xiyangyang) | Apply 报名 2027-02-14 / Submit 投稿 2027-02-15 | Online 线上 |
| [Sustain the System](https://www.hackster.io/contests/sustain-the-system) | Submit 投稿 2027-04-26 14:59 | Online 线上 |
| [TreeHacks 2027](https://treehacks.com/) | Check portal 查看入口 | [Capped 限额补贴](https://treehacks.com/) |
| [UTRA Hack Days 2027](https://hackathon.utra.ca/) | Check portal 查看入口 | [Self-funded 自理](https://hackathon.utra.ca/index.html) |
| [MIT AI Maker Hackathon](https://hcie.csail.mit.edu/ai-maker-hackathon/) | Check portal 查看入口 | Unconfirmed 待核实 |
| [HackLab Berlin](https://luma.com/raz2cujk) | Check portal 查看入口 | Unconfirmed 待核实 |
| [HackLab Munich](https://luma.com/n1lwraai) | Check portal 查看入口 | Unconfirmed 待核实 |
| [MIT iQuHACK 2027](https://iquhack.mit.edu/) | Check portal 查看入口 | Online 线上 |
| [Global Hack Week · Beginners](https://ghw.mlh.com/events/beginners-week2) | Check portal 查看入口 | Online 线上 |
| [Global Hack Week · Agents](https://ghw.mlh.com/events/agents) | Check portal 查看入口 | Online 线上 |

## Eligibility notes · 资格说明

- [Infineon Boss Battle rules](https://www.hackster.io/contests/infineon-boss-battle/rules) do not list mainland China. / 该比赛的参赛地区名单不含中国大陆。
- Confirm international entry with MakeUofT, MIT AI Maker and HackLab before booking. / 以上活动未明确境外高校资格，请先向主办方核实。
- Travel awards are conditional. Check the original policy, opt-in deadlines and origin limits. / 资助不等于全额报销，注意申请时间、出发地和资格要求。
- [HackIllinois travel](https://hackillinois.org/travel) requires opting in during registration. [Reality Scholars](https://www.realityhackatmit.com/faqs) details follow admission. / 前者报名时需勾选，后者录取后公布资助细则。

## Past-event references · 往届案例

These public retrospectives analyze organizer requirements and publicly released third-party projects.
以下复盘分析主办方公开要求和第三方已公开作品。

| Reference / 资料 | Coverage / 内容 |
| --- | --- |
| [`docs/d-robotics-2026.md`](docs/d-robotics-2026.md) | 2026 D-Robotics event facts, available hardware, and deployment constraints<br>2026 地瓜赛事信息、现场硬件和部署边界 |
| [`docs/makemit-and-benchmarks.md`](docs/makemit-and-benchmarks.md) | Public MakeMIT projects and hardware-hackathon patterns<br>公开的 MakeMIT 作品和硬件黑客松案例 |

[Hardware Hackathon Works](https://github.com/YixiaJack/hardware-hackathon-works) is a public archive of past projects and event editions, not a current-registration tracker.
[Hardware Hackathon Works](https://github.com/YixiaJack/hardware-hackathon-works) 收录往届作品和赛事届次，不提供当前报名状态追踪。

## Data and verification · 数据与核验

The JSON dataset is the source of truth. Use these registration states consistently.
JSON 数据集为唯一标准。请统一使用以下报名状态。

- `open` — the organizer shows an active registration or submission path. / 主办方页面显示报名或投稿入口开放。
- `opening_soon` — an opening is announced but applications are not open. / 已公告即将开放，尚不能报名。
- `interest_only` — only an interest form or mailing-list signup is available. / 只有意向登记或邮件订阅。
- `unverified` — an important detail remains unresolved. / 资格、状态等重要信息尚未核实。
- `closed` — applications or submissions have closed; the event may still be upcoming. / 报名或投稿已关闭，活动本身可能尚未举行。
- `ended` — the event cycle has finished. / 本届活动已结束。

We prefer organizer pages and official rules. If a detail is unavailable, record it as unverified instead of inferring it.
优先使用主办方页面和官方规则。若信息缺失，应标为未核实，不要推测填补。

## Contributing · 参与维护

Add public event information to [`data/hackathons.json`](data/hackathons.json), then update this README table when its application window is current. Link official sources for dates, eligibility, hardware, and prizes.

请将公开赛事信息添加到 [`data/hackathons.json`](data/hackathons.json)，并在报名窗口当前或即将开放时同步更新本页。日期、资格、硬件和奖金须链接到官方来源。

This repository is public. Add public event facts and released third-party project references only. Do not add unpublished team concepts, private application drafts, personal information, private repository links, credentials, or non-public sponsor details.

本仓库为公开仓库，只收录公开赛事信息和已公开的第三方作品。请勿添加未发布的团队创意、私有报名稿、个人信息、私有仓库链接、凭据或未公开的合作方信息。

Run the data validator before submitting a change.
提交前请运行数据校验工具。

```bash
python scripts/validate_data.py
```

Use the [event submission issue](../../issues/new?template=add-hackathon.yml) or the [status update issue](../../issues/new?template=update-status.yml) to propose changes.
可通过[新增赛事 issue](../../issues/new?template=add-hackathon.yml)或[更新状态 issue](../../issues/new?template=update-status.yml)提交修改建议。

---

<div align="center"><sub>Maintained for builders who bring AI beyond the screen · MIT License</sub></div>
