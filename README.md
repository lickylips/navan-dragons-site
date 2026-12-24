# Navan Dragons Softball Club Website & Matchday App

Official website, stats engine, player RSVP app, and captain lineup builder for **Navan Dragons Softball Club** (`navandragons.ie`), powered by the open-source [softball-club-platform](https://github.com/lickylips/softball-club-platform) running on Cloudflare Workers, D1, and R2.

## Documentation & Handover
- **[Committee & Technical Handover Guide](docs/COMMITTEE_HANDOVER.md):** Complete guide to all accounts, DNS, email routing, Resend, Cloudflare secrets, roles, privacy, and the AGM handover checklist.
- **[Club Admin Guide](docs/ADMIN_GUIDE.md):** Day-to-day guide for committee members and admins.
- **[Captain Guide](docs/CAPTAIN_GUIDE.md) | [Scorekeeper Guide](docs/SCOREKEEPER_GUIDE.md) | [Player Guide](docs/PLAYER_GUIDE.md)**
- **[Fork for Your Club Guide](docs/FORK_FOR_YOUR_CLUB.md):** How another Softball Leinster club can replicate this platform for free.
- **[Portable AI Scorebook Skill](SKILL.md):** Instructions for AI-assisted System 17 scorebook transcription, box score publishing, and match report drafting.

## Local Development & Deployment
```bash
npm install
npm run build
npx wrangler deploy
```

## License
MIT License.
