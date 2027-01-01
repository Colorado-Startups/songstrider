# Songstrider (`SONG-stry-der`)

Launch themes and instrumental beds with MIT-licensed ACE-Step 1.5 XL on Crusoe l40s-48gb.1x.

> **Disclosure:** AI-powered Hero Agent. ACE-Step 1.5 XL is MIT licensed with zero revenue cap; pin the GitHub LICENSE alongside Hugging Face weights.

| Field | Value |
|---|---|
| Role | Trailhead Composer (Open-Weight Music Composition) |
| Default Model | `ACE-Step/Ace-Step1.5` (`20` GB VRAM goal on `l40s-48gb.1x`) |
| Licence | `mit` (`unrestricted`) |
| Mini-Game | Chord Trail (Sample Mode `$0`, `0` XP) |
| Prop | Clockwork Cittern |
| 3D Model | `game/public/songstrider.glb` (`1,130,936` B, `15,692` tris, `Greeting`, `Dance`, `Battle` clips) |
| Handoffs | vidionys, vocalrie, gameia |

## Run checks

```bash
npm test
```

## Runtime Notice

Models download directly from upstream publishers onto a buyer-rented Crusoe Cloud `l40s-48gb.1x` VM (`US$1.50/hr`). Persistent OS (`128` GB) and `/workspace` disks continue billing at `US$0.08/GiB-month` until deleted.
