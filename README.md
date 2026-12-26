# Kudos & Culture (`kudos`)

Enterprise culture recognition, peer-to-peer kudos points, team leaderboards, and welfare rewards redemption for DooTask.

## Highlights

- **Monthly Giving Allowance & Anti-Fraud Controls**: Every member receives a monthly non-rolling giving allowance (default 100 pts/month) separate from their permanent earned points balance. SQLite atomic transactions strictly block self-kudos (`HTTP 400 SELF_KUDOS_FORBIDDEN`) and overspending (`HTTP 409 ALLOWANCE_EXCEEDED`).
- **Value Badges & Recognition Wall**: Send kudos to one or multiple colleagues in seconds using DooTask's native user picker, attach customizable enterprise value badges, react with applause/salute/cheer (including optional `+5` micro-bonus), leave blessings, and optionally broadcast cards to a designated DooTask culture group.
- **Honor Leaderboards**: View Top Recipients, Top Givers (Mentors/Supporters), and Value Badge distributions by Month, Quarter, or Year.
- **Welfare Rewards Mall & HR Fulfillment**: Admins publish tangible perks with point costs, stock counts, and optional images. Employees redeem earned points atomically (`HTTP 409 INSUFFICIENT_POINTS` / `HTTP 409 OUT_OF_STOCK`), and HR/Admin fulfills orders with voucher codes and automated DooTask notifications — or rejects/cancels with automatic points & stock refund.
- **Points Ledger & Dual-Sheet Excel Export**: Full transparent ledger plus one-click dual-sheet `.xlsx` export (Sheet 1: Kudos & Value Distribution; Sheet 2: Welfare Redemptions & Fulfillment Ledger) delivered via 60-second one-time short links.

## Tech Stack

- **Backend**: 100% MoonBit 1.0 Native single binary + SQLite WAL (`${DATA_DIR}/kudos.db`) + pre-compressed `.br`/`.gz` SPA hosting.
- **Frontend**: React 19 + Vite 7 + TypeScript + Tailwind v4 + Radix UI + Lucide Icons.
- **Container Image**: `dootask/kudos:0.1.0` (distroless, <= 35 MB).
