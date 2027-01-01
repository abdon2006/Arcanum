# Arcanum

رود ماب **Software Engineering & System Design (v2)** + المشروع `Arcanum 1`.

- **البداية:** 1 فبراير 2027
- الـ Roadmap الكامل: [`ROADMAP.md`](./ROADMAP.md)
- الخريطة الذهنية للرحلة: [`MENTAL-MAP.md`](./MENTAL-MAP.md)
- مخطط مساحة Trello: [`trello/blueprint.json`](./trello/blueprint.json)

## لينكات

- **GitHub:** https://github.com/abdon2006/Arcanum
- **Trello (roadmap):** https://trello.com/b/cKC7W3Jo
- **Trello (project):** https://trello.com/b/wEm4QPNv

## هيكل الريبو

```
Arcanum/
├── ROADMAP.md              # الرود ماب v2 المعتمد (CP0 → CP9)
├── README.md
├── trello/blueprint.json   # مخطط مساحة Trello (المصدر اللي بتتبني منه)
└── arcanum-1/              # المشروع الموحّد (CP4 → CP9) — يتضاف لما نبدأ CP4
```

## المشروع الموحّد: `Arcanum 1` (CP4 → CP9)

- الفكرة: نبدأ toy backend (auth + leaderboard + ضربة idempotent) في CP4، وبيكبر لحد production-grade في CP9 (Docker + CI + deploy + security + tests).

## الحالة

| المرحلة | الحالة |
|---|---|
| CP4 · Auth + Leaderboard + ضربة idempotent | ⬜ لم يبدأ |
| CP5 · Refactor pass | ⬜ لم يبدأ |
| CP7 · Docker + CI + Deploy (Fly.io / Render) | ⬜ لم يبدأ |
| CP8 · Security (IDOR) | ⬜ لم يبدأ |
| CP9 · Tests + Debugging | ⬜ لم يبدأ |

## قاعدة الـ DoD (لكل checkpoint)

1. جاوبت كل أسئلة الـ checkpoint من غير الرجوع للمصدر.
2. الكود شغال فعليًا (run بنجاح).
3. README فيه الـ trade-offs (مش وصف بس).
4. تقدر تشرحه في 5 دقايق (أو تسجّل نفسك).
5. تثبيت: 3 أسئلة من أقدم Checkpoints خلّصتها.
