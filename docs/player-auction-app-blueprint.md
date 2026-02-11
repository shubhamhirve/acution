# PHP Player Auction Web App Blueprint

## 1) Product Scope
This platform supports **multiple concurrent auctions** managed by different managers, with role-based access for:
- **Admin**: full platform control.
- **Manager**: controls only auctions they create.
- **Team Owners**: participate in assigned auctions and bid.
- **Public**: read-only live auction screen.

Core capabilities:
- Manager creates auctions, players, owners, purse/rule settings, sponsors.
- Team owners use a private bidding panel with watchlist + live bidding.
- Real-time auction room showing current player, current bid, bidder team.
- Post-bid sold animation and owned-player tracking.
- Public-facing live board (current player + team purse + purchase counts).

---

## 2) Suggested Tech Stack (PHP-first)

### Backend
- **Framework**: Laravel 11 (recommended) or Symfony.
- **Auth**: Laravel Sanctum (API token + SPA/mobile-friendly) or Laravel session auth.
- **RBAC**: `spatie/laravel-permission` for roles + permissions.
- **Real-time**:
  - Option A: Laravel Reverb + WebSockets.
  - Option B: Pusher-compatible websocket service.
- **Queue/Jobs**: Redis-backed queue for bid finalization events, notifications, and animations.

### Frontend
- **Server-rendered blade + Alpine.js** (simple) OR **Vue/React SPA** (best real-time UX).
- Use websocket subscriptions per auction room (`auction.{auction_id}`).

### Database
- **MySQL 8+** (or PostgreSQL).
- **Redis** for cache/locks/presence.

### Deployment
- Nginx + PHP-FPM + MySQL + Redis.
- Use Docker Compose in development.

---

## 3) High-Level Architecture

- **API Layer**: REST endpoints for CRUD and auction control.
- **Realtime Layer**: websocket channels for bid updates, countdowns, sold events.
- **Domain Services**:
  - AuctionFlowService
  - BidValidationService
  - PurseRuleService
  - RosterService
- **Event-driven**:
  - `BidPlaced`
  - `BidOutbid`
  - `PlayerSold`
  - `AuctionPaused`

Important:
- Use **database transactions** + **optimistic/pessimistic locking** on bids.
- Use a **single source of truth** for current lot state in DB (websocket only for broadcast).

---

## 4) Data Model (Core Tables)

## users
- id, name, email, password_hash, role (`admin|manager|owner`), status, created_at

## auctions
- id, manager_id, title, location, start_at, end_at, status (`draft|live|paused|ended`), visibility, config_json

## auction_owners
- id, auction_id, owner_user_id, team_name, team_logo_url, purse_total, purse_available, max_players, min_players

## players
- id, manager_id, full_name, role_type, country, age, base_price, photo_url, metadata_json

## auction_players
- id, auction_id, player_id, lot_no, status (`pending|live|sold|unsold`), sold_to_auction_owner_id, sold_price

## bids
- id, auction_id, auction_player_id, auction_owner_id, amount, bid_time, is_winning

## watchlists
- id, auction_id, owner_user_id, player_id, note

## sponsors
- id, auction_id, name, logo_url, website, priority

## purse_rules
- id, auction_id, rule_type, rule_config_json

## audit_logs
- id, user_id, auction_id, action, payload_json, created_at

## activity_snapshots (optional for analytics)
- id, auction_id, snapshot_time, team_stats_json

---

## 5) Permission Matrix (Simplified)

- **Admin**
  - Full CRUD all entities.
  - Override/pause/end any auction.
  - Global reports.

- **Manager**
  - CRUD own auctions.
  - Create/edit players for own context.
  - Create/assign team owners to own auctions.
  - Start/pause/resume/close auction.
  - Configure purse rules and sponsors.

- **Team Owner**
  - View assigned auction dashboard.
  - Place bids when auction is live.
  - Maintain watchlist.
  - View all teams + purse + purchased players.

- **Public**
  - View read-only public screen for auctions marked public/live.

---

## 6) Auction Flow (Suggested)
1. Manager creates auction and settings.
2. Manager maps owners/teams and purse limits.
3. Manager imports/adds player pool.
4. Auction goes `live`; first lot is selected.
5. Owners place bids in real-time.
6. Bid timer extends on late bids (anti-sniping rule).
7. On close, winning bid is committed transactionally:
   - deduct purse,
   - mark player sold,
   - publish `PlayerSold` event,
   - update all dashboards.
8. Move to next player.
9. Auction ends; exports and summary generated.

---

## 7) Real-Time & Concurrency Rules (Critical)
- Validate each bid against:
  - minimum increment,
  - team purse availability,
  - max roster/player category rules.
- Prevent double-finalization:
  - lock `auction_players` row when closing lot.
- Use server timestamp for bid ordering (never client time).
- If two bids are same-millisecond, tie-break by insertion id.
- Broadcast authoritative state after every accepted bid.

---

## 8) API Design (Example)

### Manager/Admin
- `POST /api/auctions`
- `POST /api/auctions/{id}/owners`
- `POST /api/auctions/{id}/players/import`
- `POST /api/auctions/{id}/start`
- `POST /api/auctions/{id}/pause`
- `POST /api/auctions/{id}/next-player`
- `POST /api/auctions/{id}/close-lot`

### Team Owners
- `GET /api/owner/auctions/{id}/dashboard`
- `POST /api/owner/auctions/{id}/watchlist/{playerId}`
- `POST /api/owner/auctions/{id}/bid`

### Public
- `GET /api/public/auctions/{id}/live`

---

## 9) UI Panels You Should Build

### Admin Console
- user/role management
- global auction monitoring
- emergency controls and logs

### Manager Panel
- auction wizard (details, owners, players, rules, sponsors)
- live control desk (current lot, timer, accept/reject, sold control)
- reports export

### Team Owner Panel
- dashboard: purse, roster, available players, watchlist
- live bidding screen: current player, current highest bid/team, bid controls
- purchased players list and all-team purse board

### Public Screen
- current player card
- current bid + leading team
- teams purse and bought count
- sponsor ticker/branding strip

---

## 10) Security Checklist
- Enforce RBAC on every endpoint.
- Rate-limit bid endpoint.
- CSRF + secure cookies (if session-based).
- IP/device logging for sensitive actions.
- Audit trail for:
  - bid reversals,
  - purse edits,
  - manual sold overrides.
- Encrypt credentials and reset flows for team owners.

---

## 11) Suggestions to Improve Product Quality
1. **Use a draft + simulation mode** so managers can dry-run auctions before going live.
2. **Bulk player import via CSV/Excel** to save manager effort.
3. **Auto bid increment ladder** (e.g., +10k under 1L, +25k above 1L, etc.).
4. **Smart alerts** for owners (low purse, roster constraints, watched player in queue).
5. **Pause with reason codes** (network, dispute, admin review).
6. **Dispute resolution workflow** with reversible decisions and full audit history.
7. **Broadcast delay option** for public screen (e.g., 2–5s) for moderation.
8. **Sponsor slots** configurable by lot/event segment.
9. **Post-auction analytics**: purse efficiency, role/category spend, unsold rates.
10. **Backup + reconnect strategy** in live mode (resume state after disconnect).

---

## 12) Suggested Build Roadmap

### Phase 1 (MVP)
- Auth + role model.
- Auction CRUD (manager scoped).
- Player CRUD/import.
- Team owner assignment.
- Basic live bidding with websocket + purse deduction.
- Public live screen.

### Phase 2
- Advanced purse/roster rules.
- Watchlists + notifications.
- Audit logs + admin controls.
- Sponsor modules.

### Phase 3
- Analytics dashboards.
- Multi-language support.
- Mobile-optimized owner/public screens.
- High-availability scaling.

---

## 13) Practical Next Step
Start by implementing **domain-correct backend rules first** (bid validation, purse math, sold finalization), then build real-time UI on top. In auction products, correctness is more important than visuals in early versions.
