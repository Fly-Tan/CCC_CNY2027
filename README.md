# CCC CNY 2027 — 喜气洋洋 YOUNG

Documentation and brand assets for the **UTP Chinese Cultural Club (UTPCCC)** Chinese New Year 2027 campaign, *喜气洋洋 YOUNG*, and its Power Automate email workflow.

---

## Repository structure

```
CCC_CNY2027/
├── README.md
├── assets/
│   ├── email-header-cny2027.webp          # shared campaign header banner (1200×360)
│   └── footers/                           # per-member email footer banners (1200×360)
│       ├── footer-yuen-ming-kit.webp
│       ├── footer-tan-hock-lai.webp
│       ├── footer-tang-xiang-en.webp
│       ├── footer-sharon-chung-yi-wen.webp
│       ├── footer-ngu-ee-ong.webp
│       ├── footer-yuen-jie-qi.webp
│       └── footer-janice-koo-mei-rui.webp
├── emails/                                # one Power Automate HTML body per sender
│   └── CNY2027-Invitation-<sender>.html
├── docs/
│   ├── CNY2027-Marketing-Proposal-v1.1.6.pdf
│   └── emails/                            # the same seven bodies as .docx, plus a zip
└── templates/
    └── cny2027-letterhead-template-v2.docx   # A4 letterhead, logo + footer rule
```

## Documents

| File | Description | Pages | Version | Date |
|---|---|---|---|---|
| `docs/CNY2027-Marketing-Proposal-v1.1.6.pdf` | Full marketing proposal — club introduction, past events, event overview, sponsorship details, conclusion and contacts | 16 | v1.1.6 | 25 Nov 2026 |
| `templates/cny2027-letterhead-template-v2.docx` | A4 letterhead template: CNY logo top, rule and campaign line at the foot | 1 | v2 | — |

**Proposal credits** — drafted by Yuen Ming Kit (阮铭杰), designed by Ma Zhicheng (马致程), reviewed by Ethan Chan Sing Hong (陈莨洭).

## Email signature assets

The `assets/` folder holds the web banners used in the CNY 2027 Power Automate email flow. Each message pairs the shared header with the sender's personal footer.

**Header** — `assets/email-header-cny2027.webp`: campaign lockup, shared by all senders.

**Footers** — one per PR & Sponsorship team member:

| File | Name | 姓名 | Role | Phone | Email |
|---|---|---|---|---|---|
| `footer-yuen-ming-kit.webp` | Yuen Ming Kit | 阮铭杰 | HOD of PR and Sponsorship | +60 10-837 8475 | yuen_25013978@utp.edu.my |
| `footer-tan-hock-lai.webp` | Tan Hock Lai | 陈福铢 | AHOD of PR and Sponsorship | +60 16-509 7328 | tan_25013902@utp.edu.my |
| `footer-tang-xiang-en.webp` | Tang Xiang En | 邓祥恩 | Supervisor of PR and Sponsorship | +60 11-1151 2093 | xiang_25014792@utp.edu.my |
| `footer-sharon-chung-yi-wen.webp` | Sharon Chung Yi Wen | 钟怡雯 | Committee of PR and Sponsorship | +60 16-660 7272 | sharon_25000303@utp.edu.my |
| `footer-ngu-ee-ong.webp` | Ngu Ee Ong | 吴宜恩 | Committee of PR and Sponsorship | +60 19-818 9635 | ee_24006532@utp.edu.my |
| `footer-yuen-jie-qi.webp` | Yuen Jie Qi | 袁洁期 | Committee of PR and Sponsorship | +60 16-511 2685 | jie_24005727@utp.edu.my |
| `footer-janice-koo-mei-rui.webp` | Janice Koo Mei Rui | 辜美睿 | Committee of PR and Sponsorship | +60 17-328 4712 | janice_24005885@utp.edu.my |

### Conventions

- Format: WebP, 1200 × 360 px, RGB — sized for a 600 px wide email column at 2× density.
- Naming: `email-header-<campaign>.webp` and `footer-<full-name-kebab-case>.webp`.
- When a team member changes, add a new `footer-<name>.webp`; do not overwrite an existing banner, so older mail references stay valid.

## Power Automate emails

Seven ready-to-paste HTML bodies, one per committee member. Each pairs the shared header with that sender's own footer and carries their signature block.

| Sender | HTML | Word copy |
|---|---|---|
| Yuen Ming Kit | `emails/CNY2027-Invitation-yuen-ming-kit.html` | `docs/emails/CNY2027-Invitation-yuen-ming-kit.docx` |
| Tan Hock Lai | `emails/CNY2027-Invitation-tan-hock-lai.html` | `docs/emails/CNY2027-Invitation-tan-hock-lai.docx` |
| Tang Xiang En | `emails/CNY2027-Invitation-tang-xiang-en.html` | `docs/emails/CNY2027-Invitation-tang-xiang-en.docx` |
| Sharon Chung Yi Wen | `emails/CNY2027-Invitation-sharon-chung-yi-wen.html` | `docs/emails/CNY2027-Invitation-sharon-chung-yi-wen.docx` |
| Ngu Ee Ong | `emails/CNY2027-Invitation-ngu-ee-ong.html` | `docs/emails/CNY2027-Invitation-ngu-ee-ong.docx` |
| Yuen Jie Qi | `emails/CNY2027-Invitation-yuen-jie-qi.html` | `docs/emails/CNY2027-Invitation-yuen-jie-qi.docx` |
| Janice Koo Mei Rui | `emails/CNY2027-Invitation-janice-koo-mei-rui.html` | `docs/emails/CNY2027-Invitation-janice-koo-mei-rui.docx` |

`docs/emails/CNY2027-PowerAutomate-Emails.zip` bundles the seven Word copies.

**Subject:** Invitation to Sponsor: Chinese New Year Celebration — Year of the GOAT 2027 (喜气羊洋)

**Usage:** Power Automate → *Send an email (V2)* → Body → `</>` code view → paste. The visual editor strips the markup, so never paste there.

**Dynamic content:** the greeting uses `@{items('For_each')?['Name ']}` — the list column must be `Name` followed by a space.

**Why JPEG:** the banners are authored as WebP, which Outlook does not render. `assets/email/` holds a JPEG copy of the header and of every footer for that reason.

## Letterhead template

`templates/cny2027-letterhead-template-v2.docx` is the A4 stationery used for official letters. The artwork is one transparent 2481 × 3508 px PNG anchored to the page centre, so it prints identically at any margin setting.

| Element | Position from top of page |
|---|---|
| CNY logo lockup | 0.9 – 3.6 cm |
| Footer rule | 27.9 cm |
| "Chinese New Year 2027" / "Year of the GOAT" | 28.3 – 28.7 cm |

When a document is built on this template, keep body text between **3.9 cm** and **27.7 cm** from the top so it clears the logo and the footer rule.

**Page background: `#FFF6E9`.** The colour is baked into the letterhead image rather than set as a Word page colour, so it survives printing, PDF export and Google Docs — Word's own page-colour setting does not print by default.

## Version history

| Version | Date | Change |
|---|---|---|
| v1.1.6 | 25 Nov 2026 | Proposal and email signature assets as published |
| v2 | 10 Dec 2026 | Added CNY 2027 letterhead template |
| v2 | 10 Dec 2026 | Template background set to `#FFF6E9` |

---

© UTP Chinese Cultural Club. The organiser reserves the right of final interpretation of all contents.
