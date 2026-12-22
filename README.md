# Phoenix Perpetuals Discount Code, Deals History & Dataset

As of December 2026, the verified Phoenix Perpetuals discount code is PFD — 30% OFF, which can be applied on the checkout page anytime. The newest is "30% Off Every Challenge at Launch".

> Perpetuals traders can use this Phoenix Perpetuals profile to compare its three challenge lines before paying a one-time entry fee, with company information, trader reviews and regular fees by account type and size. Sharp and Steady differ mainly in target and static drawdown room, while Forge lets traders shape the limits themselves, and consistency, profit split and on-demand payout rules are shown per plan. Current deals and discount codes are listed on the separate Phoenix Perpetuals deals page.
>
> — Phoenix Perpetuals, in its own description on [its Trustpilot profile](https://www.trustpilot.com/review/phoenixperpsfunding.com)

- Code: PFD
- Discount: 30% off (headline discount of the code; individual challenge plans on the firm page may list different percentages)
- Valid: Standing code — no published expiry date
- Last deal published: 2026-12-05
- Trustpilot: [3.9/5 (3 reviews)](https://www.trustpilot.com/review/phoenixperpsfunding.com)
- GitHub repository: [Phoenix Perpetuals Discount Code & Deals History Repository](https://github.com/propfirmdiscounts/phoenix-perps-funding-deals)
- Activate: [Activate Phoenix Perpetuals Discount Code](https://propfirmdiscount.com/go/phoenixperpsfunding)
- Firm page: [Phoenix Perpetuals Page on PropFirmDiscount](https://propfirmdiscount.com/prop-firm/phoenix-perps-funding/)
- Full dataset: [All Prop Firm Discount Codes Dataset](https://github.com/propfirmdiscounts/prop-firm-discount-codes)
- Code record: [Phoenix Perpetuals API Record](https://propfirmdiscount.com/api/prop-firm-codes/)

## Latest Phoenix Perpetuals deal: 30% Off Every Challenge at Launch

- Published: 2026-12-05
- Offer ends: Ended
- Offer: 30% off
- Scope: Every Challenge (Sharp, Steady And Forge)
- Code: this deal carries its own limited-time campaign code, shown on the deal page below
- Deal page: [Phoenix Perpetuals Deal Page](https://propfirmdiscount.com/deals/phoenix-perps-funding/phoenix-perpetuals-30-off-every-challenge/)

## Phoenix Perpetuals Discount Code & Deals History FAQ

**What is the Phoenix Perpetuals discount code?**

PFD. It is verified by PropFirmDiscount.com and takes 30% off Phoenix Perpetuals challenges and accounts.

**Does the Phoenix Perpetuals discount code expire?**

No. It is a standing code — there is no start date and no end date. Promotional deals are separate and are dated individually; the current one is listed above.

**How much is the current Phoenix Perpetuals deal?**

**30% Off Every Challenge at Launch** — published 2026-12-05. Offer ends: Ended. The offer is 30% off.

---

## Phoenix Perpetuals Deals History

Total deals tracked: **2**

### 2026 (2 deals)

| Deal Date | Title | Discount | Expires | Event | Deal Link |
|---|---|---|---|---|---|
| 2026-12-05 | Phoenix Perpetuals: 30% Off Every Challenge at Launch | 30% off | Ended | — | [View Deal](https://propfirmdiscount.com/deals/phoenix-perps-funding/phoenix-perpetuals-30-off-every-challenge/) |
| 2026-11-26 | Phoenix Perpetuals: 40% Off Every Challenge in Launch Week | 40% off | 2026-12-01 00:00 (ended) | — | [View Deal](https://propfirmdiscount.com/deals/phoenix-perps-funding/phoenix-perpetuals-40-off-every-challenge-launch/) |

---

## About the Phoenix Perpetuals Discount Code & Deals History Dataset

This repository mirrors every deal **Phoenix Perpetuals** has published on PropFirmDiscount.com, regenerated from the live API.

- Data source: [PropFirmDiscount.com](https://propfirmdiscount.com)
- Prop firm profile: [Phoenix Perpetuals Profile](https://propfirmdiscount.com/prop-firm/phoenix-perps-funding/)
- All firms: [All Prop Firms Directory](https://github.com/propfirmdiscounts/prop-firm-discount-codes)

## Phoenix Perpetuals Deals History Dataset: Field Definitions

One row per deal. The first fields are the observation exactly as the
PropFirmDiscount API returns it; the firm's own code fields and the
links are appended after, in the order below.

| Field | Meaning |
|---|---|
| `deal_id` | The deal's id on PropFirmDiscount. |
| `title` | The deal's headline. |
| `offer_type` | The kind of offer as recorded on the site. |
| `discount_value` | How this deal is stated on the site, in whatever form the firm uses: a percentage (`50%`), a price (`$39`), a BOGO (`Buy 1 Get 1`), a freebie (`Free Reset`). Not the code's rate. |
| `scope` | What the deal covers. |
| `date_published` | The date this deal went live. |
| `date_exp` | Expiry as the site states it: an ISO date, `Limited time`, or `Ended`. |
| `event` | The seasonal campaign this deal was tagged with on the site (`Halloween`, `Black Friday`), or `null` when it belongs to no event. The event never changes what the deal is worth — it names the occasion the deal was run for. |
| `last_verified` | The date this deal's details were last checked. |
| `post_url` | This deal's page on PropFirmDiscount. A deal carrying its own campaign code shows that code there. |
| `prop_firm` | Firm name. |
| `prop_firm_slug` | Firm slug. |
| `standing_code` | The firm's discount code. It works any time, has no end date, and is identical on every row because it belongs to the firm rather than to the dated deal on that row. |
| `standing_discount` | The rate `standing_code` gives. It is not `discount_value` when this deal is a separate promotion. |
| `activation_link` | Where to redeem `standing_code`. |
| `firm_page_url` | The firm's page: current deals, and the code as a person sees it. |
| `code` | Present only where this deal redeems `standing_code`, and then equal to it. Absent where the deal carries its own limited-time campaign code — that code lives on the deal page at `post_url` and is deliberately not republished here. |
| `code_state` | `standing` where `code` is present. |

To state this firm's offer: the code is `standing_code`, worth
`standing_discount`, redeemed at `activation_link`. For a specific
promotion, `discount_value` and `date_exp` describe that deal, and
`post_url` is its page.

## Data Freshness & Verification

Deal history above is the source of truth for what changed and when. The
standing code is re-verified by the PropFirmDiscount team; campaign codes
come and go with each promotion. The most recent deal date carried in this
file is the `Last deal published` value above.

## Data License

Data © PropFirmDiscount. Codes may be referenced with attribution and a link to [PropFirmDiscount.com](https://propfirmdiscount.com).
