# ELITEDOMAINS MCP Server

Register and transfer domains, backorder expiring domains, run sale pages,
answer buyers and read the invoices behind it all — from any AI agent that speaks the
[Model Context Protocol](https://modelcontextprotocol.io).

This is the official MCP server of **[ELITEDOMAINS](https://elitedomains.com)**. There is
nothing to install, clone or run: point an MCP client at `https://mcp.elitedomains.com`,
authenticate with a personal access token from your ELITEDOMAINS account, and the
70 tools below appear.

|  |  |
| --- | --- |
| **Endpoint** | `https://mcp.elitedomains.com` (clients configured with `https://mcp.elitedomains.de` keep working) |
| **Transport** | Streamable HTTP |
| **Authentication** | OAuth 2.1 with Dynamic Client Registration, or a bearer token — the same personal access token as the REST API |
| **Tools** | 70 |
| **Server version** | 1.3.0 |
| **Price** | free; you pay for the domains you buy, not for the interface |
| **Operator** | [ELITEDOMAINS](https://elitedomains.com), Germany |

## What we offer

Domain registration and domain portfolio management. Also a domain marketplace, domain
backordering and domain monitoring. Sell your domains with our beautiful sales pages. In
addition some nice domain tools, like SEDO synchronization or AuthInfo2 codes for `.de`
domains.

With our MCP Server you can search and filter your portfolio, check availability and exact
order costs, register and transfer domains, update owner handles and redirects, and order
AuthInfo/AuthInfo2 codes. Backorder expiring `.de` domains with our .de Backorder service. Create and
price sales pages, respond to buyer inquiries with counteroffers, sync listings to SEDO, and
review transactions and invoices. All TLDs are supported; Backorder, AuthInfo2, and
transit features are `.de`-only. The connector operates exclusively on your own account
with the permissions you grant, and paid actions are billed exactly as they are in the web
app.

## Who we are

[ELITEDOMAINS](https://elitedomains.com) is an independent, owner-operated German domain
provider. Two domainers founded it in 2017 and opened it to everyone in 2018, because the
control panels they had to work with every day were built for people who own one domain,
not a few thousand — and the motto has not changed since: by domainers for domainers.

We write every line of the platform ourselves and run our own registry connections,
including a direct one to [DENIC](https://www.denic.de), the registry behind `.de`.
That is where the deep `.de` features come from:
[catching expiring `.de` domains](https://elitedomains.com/de-catcher), ordering an
[AuthInfo2 code](https://elitedomains.com/auth-info-2-code), dispute alerts and a DENIC
monitor. On top of that sits the part of the business our customers earn money with:
[selling domains](https://elitedomains.com/domains-verkaufen) through sale pages with an
escrow-secured instant purchase, a marketplace, and Sedo synchronisation.

The MCP server exposes that platform, tool for tool, to an agent working on your
behalf. It is the same account, the same portfolio and the same prices you see when you
log in — [see for yourself](https://elitedomains.com/preise).

## What you can do with it

- **Domains** — search and filter the portfolio, check availability and what an order
  would cost, register and transfer, change nameservers, redirector and owner, order
  AuthInfo / AuthInfo2, delete or hand a domain into transit, set tags, list on Sedo.
- **Owner handles** — list, create and update the contact handles behind the domains.
- **Sale pages** — create, price, update and remove the pages a domain is offered on.
- **Buyer leads** — read incoming enquiries, send a counter-offer, accept a suggested
  price.
- **Notes and journal** — the private notes on a domain, and the log of what changed.
- **Transactions and invoices** — past sales, invoices with their line items, and the
  service records behind a position.
- **Backorder** — find `.de` domains about to be deleted in the droplist (RGP and
  quarantine), then order, review and cancel backorders for them.

All TLDs we offer are supported; the DENIC-specific features (backorder, AuthInfo2,
transit) are `.de` only. The `domain-prices` tool answers what a TLD costs for your
account, and `check-domain-order` what a specific order would cost. The price of an
order is charged once; what the domain costs after that is its renewal price, yearly —
or monthly, if your account has a monthly `.de` runtime.

## Getting started

**1. An ELITEDOMAINS account.** [Sign up](https://app.elitedomains.com/register) — free,
and you only pay for what you register.

**2. API access.** Included with every account, there is nothing to request. If the
server answers that API access has been disabled for your account, write to
[support](https://elitedomains.com/kontakt) or use the chat in the app. The
[FAQ entry](https://elitedomains.com/faq/wie-funktioniert-api-schnittstelle) has more on
the API.

**3. A personal access token.** Create one under
[Settings → API](https://app.elitedomains.com/account/settings#api). You choose its scopes when
you create it and cannot change them afterwards, so grant only what the agent should be
able to do — see [Scopes](#scopes) below. The token is shown once.

**4. Point your client at the server.**

### Claude Code

```bash
claude mcp add --transport http elitedomains https://mcp.elitedomains.com \
  --header "Authorization: Bearer YOUR_TOKEN"
```

### Claude Desktop, Cursor, VS Code and other HTTP-capable clients

```json
{
  "mcpServers": {
    "elitedomains": {
      "type": "http",
      "url": "https://mcp.elitedomains.com",
      "headers": {
        "Authorization": "Bearer YOUR_TOKEN"
      }
    }
  }
}
```

### Clients that only speak stdio

Bridge the HTTP server into a local process with
[`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "elitedomains": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote", "https://mcp.elitedomains.com",
        "--header", "Authorization: Bearer YOUR_TOKEN"
      ]
    }
  }
}
```

Your token is a password to a portfolio that costs real money to change. Keep it out of
repositories and shared configuration files, and revoke it in
[Settings → API](https://app.elitedomains.com/account/settings#api) the moment you suspect it
leaked.

## Scopes

A token carries scopes of the form `<resource>:<access>`, for example `domains:read` or
`offers:write`. Every tool requires exactly one, listed in the tables below, and the
server only offers an agent the tools its token actually covers: authenticate with a
read-only token and no tool that changes anything is even visible.

Write includes read — `domains:write` also covers `domains:read`. Two broader grants
exist as well: `read` covers every read scope and `write` every scope at all, both
including resources we add later.

Calling a tool the token has no scope for fails with a message naming the missing
scope, rather than doing half the work.

## Tools

Every tool mirrors one REST endpoint of the
[ELITEDOMAINS API](https://app.elitedomains.com/docs), which documents each parameter,
each response field and each error. Arguments, validation and results are identical —
whichever interface you use, you are talking to the same code.

Tools marked ⚡ execute an operation at a registry and count against the stricter of the
two rate limits (see [Rate limits](#rate-limits)).

### Domains

| Tool | What it does | REST | Scope |
| --- | --- | --- | --- |
| `list-domains` | List the domains in the authenticated account, with filtering, ordering and pagination. | `GET /domains` | `domains:read` |
| `list-domain-filters` | List the tags and TLDs available to filter the domains listing by, with counts. | `GET /domains/filters` | `domains:read` |
| `check-domain` ⚡ | Check the registry status of a domain (free, connect, ...). Also returns the order preview fields of check-domain-order (action, periods, one-time price, renew, billing). | `GET /domains/check` | `domains:read` |
| `check-domain-order` ⚡ | Preview an order for a domain before placing it: registry status, resulting action (register/transfer), available periods with their one-time cost, the recurring renewal price (renew, yearly or monthly) and how the order would be billed (instant vs. monthly invoice). | `GET /domains/order/check` | `domains:read` |
| `domain-prices` | Get the prices valid for this account per TLD (registration, transfer, renewal, restore) with active promotions, individual prices, scheduled price changes, the renewal runtime and how many domains the account holds per TLD. Filter by TLDs or domain names, and by portfolio, promotion, price_update or custom. Read each price with its interval: registration is a one-time fee, renewal is the recurring yearly or monthly price. | `GET /domains/prices` | `domains:read` |
| `register-domain` ⚡ | Register a single domain or transfer one into the account. Each call is charged and invoiced on its own; for several domains use order-domains. | `POST /domains` | `domains:write` |
| `order-domains` ⚡ | Register and/or transfer up to 250 domains in one order, paid with a single charge and billed on a single invoice. Each domain may carry its own settings. Runs in the background; check progress with get-domain-order. | `POST /domains/orders` | `domains:write` |
| `get-domain-order` | Get the state of a domain order placed with order-domains: the result of each domain, the payment and the invoice. | `GET /domains/orders/{id}` | `domains:read` |
| `update-domain` ⚡ | Update a domain's redirector settings and/or owner handle. | `PATCH /domains` | `domains:write` |
| `add-dns-records` ⚡ | Add single DNS records to a domain. Its other records, DNSSEC and redirects stay as they are, unlike with update-domain, which replaces the whole list. | `POST /domains/records` | `domains:write` |
| `remove-dns-records` ⚡ | Remove single DNS records from a domain, matched by type, name and value (MX also by prio). Its other records, DNSSEC and redirects stay as they are. | `DELETE /domains/records` | `domains:write` |
| `delete-domain` ⚡ | Delete a domain, or put it into the transit state instead of deleting. | `DELETE /domains` | `domains:write` |
| `set-domain-tags` | Assign tags to a domain in the account. | `POST /domains/tags` | `domains:write` |
| `get-domain-auth-info` ⚡ | Get the AuthInfo (transfer) code for a domain in the account. | `GET /domains/authinfo` | `domains:write` |
| `check-auth-info2` ⚡ | Check whether AuthInfo2 can be ordered for a domain (needed for some inbound transfers). | `GET /domains/authinfo2/check` | `domains:read` |
| `order-auth-info2` ⚡ | Order AuthInfo2 for a domain (required for certain inbound transfers). | `POST /domains/authinfo2` | `domains:write` |
| `sedo-add-domain` | List a domain for sale on Sedo at the given price. | `POST /domains/sedo` | `domains:write` |

### Handles

| Tool | What it does | REST | Scope |
| --- | --- | --- | --- |
| `list-handles` | List the contact handles in the authenticated account (paginated). | `GET /handles` | `handles:read` |
| `create-handle` ⚡ | Create a new contact handle. Handles provide the domain contact information used at the registry. | `POST /handles` | `handles:write` |
| `update-handle` ⚡ | Update an existing contact handle. Only include the fields you want to change. | `PATCH /handles/{id}` | `handles:write` |

### Offers

| Tool | What it does | REST | Scope |
| --- | --- | --- | --- |
| `list-offers` | List the sale pages (domain offers) in the account, with filtering, ordering and pagination. | `GET /offers` | `offers:read` |
| `list-offer-filters` | List the tags and TLDs available to filter the sale pages (offers) listing by, with counts. | `GET /offers/filters` | `offers:read` |
| `get-offer-verification` | Get how to verify an external sale page: your account's verification nameservers (switch to them only after create-offer, which sets up the zone), or the TXT record (and optional A record) to add while keeping the current nameservers. | `GET /offers/verification` | `offers:read` |
| `create-offer` | Create a sale page (domain offer) for a domain in the account. | `POST /offers` | `offers:write` |
| `update-offer` | Update the configuration of a sale page (domain offer) in the account, e.g. template, price, status, or content. | `PATCH /offers` | `offers:write` |
| `update-offer-price` | Update the asking price of a sale page (domain offer) in the account. | `PATCH /offers/price` | `offers:write` |
| `delete-offer` | Delete a sale page (domain offer) from the account. The domain itself is not affected. | `DELETE /offers` | `offers:write` |
| `list-offer-statistics` | List visitor and checkout figures (visitors, checkout steps, sales, abandoned checkouts) of every sale page over a period of 7, 30, 90 or 365 days or all time, plus the account total. | `GET /offers/statistics` | `offers:read` |
| `get-offer-statistics` | Get the daily visitor and checkout figures and the referring sources of one sale page for a date range of up to 366 days, including today. | `GET /offers/statistics/daily` | `offers:read` |
| `list-portfolios` | List the account's portfolios (titled collections of sale pages with a public page), with type, publication, domain count and the filter of dynamic ones. List a portfolio's domains with list-offers and its portfolio argument. | `GET /portfolios` | `offers:read` |
| `get-portfolio` | Get one portfolio with its publication settings and, for a dynamic one, its filter. | `GET /portfolios/{id}` | `offers:read` |
| `create-portfolio` | Create a portfolio: static (add domains with add-portfolio-domains) or dynamic (holds what its filter matches). It starts private unless private is false. | `POST /portfolios` | `offers:write` |
| `update-portfolio` | Change a portfolio's title, address, description, type, filter, publication (active, private, listed, statistics) or remove its image. Only the fields sent change. Switching to dynamic without a filter replaces assigned domains with all sale pages. | `PATCH /portfolios/{id}` | `offers:write` |
| `delete-portfolio` | Delete a portfolio. Its sale pages stay; links to the portfolio stop working. | `DELETE /portfolios/{id}` | `offers:write` |
| `add-portfolio-domains` | Add sale pages to a static portfolio by domain name; the answer counts what was skipped. | `POST /portfolios/{id}/domains` | `offers:write` |
| `remove-portfolio-domains` | Remove sale pages from a static portfolio by domain name. The sale pages themselves stay. | `DELETE /portfolios/{id}/domains` | `offers:write` |
| `list-bundles` | List the account's bundles (several internal sale pages sold together at one price), with their domain count and why a bundle cannot be bought. | `GET /bundles` | `offers:read` |
| `get-bundle` | Get one bundle with every domain it holds and, per domain, why it keeps the bundle from being bought. | `GET /bundles/{id}` | `offers:read` |
| `create-bundle` | Create an empty bundle from a name, a price and a mode; add its domains with add-bundle-domains. | `POST /bundles` | `offers:write` |
| `update-bundle` | Change a bundle's name, description, price, mode, active flag or whether buyers may suggest a price. Only the fields sent change. | `PATCH /bundles/{id}` | `offers:write` |
| `delete-bundle` | Delete a bundle. Its sale pages stay and are free again. | `DELETE /bundles/{id}` | `offers:write` |
| `add-bundle-domains` | Add sale pages to a bundle by domain name. Only internal sale pages not in another bundle go in; the answer counts what was skipped. | `POST /bundles/{id}/domains` | `offers:write` |
| `remove-bundle-domains` | Remove sale pages from a bundle by domain name. The sale pages themselves stay. | `DELETE /bundles/{id}/domains` | `offers:write` |
| `list-offer-links` | List your offer links (links with your price for a sale page), optionally for one domain or status. | `GET /offer-links` | `offers:read` |
| `create-offer-link` | Create an offer link: whoever opens it buys the domain at your price, also on sale pages without price suggestions. Nothing is sent. | `POST /offer-links` | `offers:write` |
| `withdraw-offer-link` | Withdraw an offer link; it stops working at once. | `DELETE /offer-links/{id}` | `offers:write` |

### Leads

| Tool | What it does | REST | Scope |
| --- | --- | --- | --- |
| `list-leads` | List the leads (interested buyers) across the account's sale pages, with filtering by domain, ordering and pagination. | `GET /leads` | `leads:read` |
| `send-counter-offer` | Send a counter-offer (new asking price) for a lead, or the seller's first price if the lead had none yet. | `POST /leads/{id}/counter-offer` | `leads:write` |
| `accept-price-suggestion` | Accept a lead's pending buyer price suggestion. | `POST /leads/{id}/accept` | `leads:write` |
| `get-lead-messages` | Read the course of a negotiation (lead): messages of buyer and seller, price suggestions, offers and events, oldest first. | `GET /leads/{id}/messages` | `leads:read` |
| `send-lead-message` | Send a message to the buyer of a lead. The text reaches the buyer as written; the buyer gets one email for unread messages after five minutes. | `POST /leads/{id}/messages` | `leads:write` |
| `archive-lead` | Archive a lead (end the negotiation). A pending buyer price suggestion is turned down by email. | `POST /leads/{id}/archive` | `leads:write` |
| `withdraw-counter-offer` | Withdraw your open counter-offer to a lead. Its checkout link stops working and the buyer is told. | `POST /leads/{id}/withdraw-offer` | `leads:write` |

### Notes

| Tool | What it does | REST | Scope |
| --- | --- | --- | --- |
| `list-notes` | List the account's private domain notes, with filtering by domain, ordering and pagination. | `GET /notes` | `notes:read` |
| `update-note` | Write the account's private note for a domain, replacing any existing note on it. | `PATCH /notes` | `notes:write` |
| `delete-note` | Remove the account's private note from a domain. The domain itself is not affected. | `DELETE /notes` | `notes:write` |

### Journal

| Tool | What it does | REST | Scope |
| --- | --- | --- | --- |
| `list-journal` | List the journal entries recording changes made to the account's domains, with filtering by domain, type and source, and pagination. | `GET /journal` | `journal:read` |

### Transactions

| Tool | What it does | REST | Scope |
| --- | --- | --- | --- |
| `list-transactions` | List your domain sale transactions, with filtering by domain, sorting, and pagination. | `GET /transactions` | `transactions:read` |
| `submit-transaction-authcode` ⚡ | Hand in the AuthInfo code of an external domain you sold, once the buyer has paid (the transaction shows awaiting_authcode). The code is checked at the registry where possible before it is accepted. | `POST /transactions/{id}/authcode` | `transactions:write` |

### Invoices

| Tool | What it does | REST | Scope |
| --- | --- | --- | --- |
| `list-invoices` | List the account's invoices with number, date, status, payment method and amounts. | `GET /invoices` | `invoices:read` |
| `get-invoice` | Get a single invoice including its line items (positions). | `GET /invoices/{id}` | `invoices:read` |
| `list-invoice-services` | List an invoice's service records (Leistungsabrechnung): one record per billed domain or service. | `GET /invoices/{id}/services` | `invoices:read` |

### Backorder

| Tool | What it does | REST | Scope |
| --- | --- | --- | --- |
| `list-catcher-orders` | List the backorder (catcher) orders in the authenticated account, with filtering, ordering and pagination. | `GET /backorder/catcher` | `catcher:read` |
| `list-droplist` | List domains about to be deleted that can be backordered: .de RGP domains (deleted, in the redemption grace period), .de quarantine domains (failed owner verification) and deleted .ch, .li and .at domains (type `drop`), with type, estimated drop date and its precision, detected AuthInfo2, rating, DNS usage of other TLDs and whether you have added them. | `GET /backorder/droplist` | `catcher:read` |
| `list-catcher-filters` | List the tags and TLDs available to filter the backorder (catcher) orders listing by, with counts. | `GET /backorder/catcher/filters` | `catcher:read` |
| `catcher-info` | Get backorder (catcher) information for a specific domain name. | `GET /backorder/catcher/info` | `catcher:read` |
| `create-catcher-order` ⚡ | Place a backorder (catcher) for a domain so it is caught when it drops: a .de domain in RGP or quarantine, or a .ch, .li or .at domain from the droplist. The minimum price depends on the TLD, see the price parameter. | `POST /backorder/catcher` | `catcher:write` |
| `delete-catcher-order` | Remove a backorder (catcher) order for a domain. | `DELETE /backorder/catcher` | `catcher:write` |

### Playbooks

| Tool | What it does | REST | Scope |
| --- | --- | --- | --- |
| `list-playbooks` | List the playbooks: step-by-step guides for common tasks (e.g. registering domains), with what to ask the customer and what to confirm before acting. Read one with get-playbook before starting such a task. | `—` | `—` |
| `get-playbook` | Read a playbook by name (see list-playbooks): the steps for a common task, the questions to ask the customer and the confirmations to get before anything is charged or changed. Follow it. | `—` | `—` |

## Paid actions

Registering a domain, transferring one in and catching a `.de` domain cost money, and
an agent can trigger all three. They are billed exactly as they are in the web app:
through the monthly collective invoice if your account has monthly billing for that
TLD, and otherwise charged **instantly** to your stored payment method. An order is
rejected when there is no usable payment method.

`check-domain-order` answers what an order would do, which periods are available, what
it would cost and how it would be billed — without ordering anything. It is the tool an
agent should reach for before `register-domain`.

**Several domains belong in one order.** Each `register-domain` call is charged and
invoiced on its own, so registering 200 domains that way means 200 card charges and 200
invoices. `order-domains` takes up to 250 registrations and transfers — each with its own
DNS settings, handle or tags if needed — authorizes the total once, and charges only the
domains that succeed, on a single invoice. The order runs in the background;
`get-domain-order` reports how far it got.

## Rate limits

Two limits apply per account, and REST and MCP share the counters:

- Tools that reach a registry (marked ⚡ above): **100 requests/minute, 1,000/day**.
  Between 02:00 and 04:00 (Europe/Berlin), DENIC's droptime, both ceilings drop
  tenfold, to **10/minute and 100/day** — and the daily one applies to the same
  counter you have been filling since midnight, it is not a fresh allowance for the
  window. An account that has already made 100 registry calls before 02:00 has nothing
  left for the droptime; plan the day around the window rather than the other way
  round.
- Everything else: **600 requests/minute, 20,000/day**, not reduced during droptime.

Those are the defaults — talk to us if your workload needs more.

## Sandbox mode

Every tool takes a `sandbox` argument. With `sandbox: 1` the call is authenticated and
validated exactly as usual, but nothing is written, nothing is ordered and nothing is
charged — the safe way to let a new agent loose on a real portfolio for the first time.

Every write tool's answer to a dry run carries `"simulated": true`, and its message says what
would have happened ("Note would be saved (sandbox mode)"). The call is checked like a real
one: a dry run fails where the real call would fail, with the same status. What it cannot
check is the registry's own verdict — whether a domain is still free, whether an AuthInfo
code fits.

The tools' input schemas do not list the argument, so a model will not reach for it on
its own: put it in your client's instructions ("always call the ELITEDOMAINS tools with
sandbox: 1") for as long as you want a dry run.

## Simulation tokens

The surer way to a dry run is a token created with **Simulation mode** in the API
settings. Every call with it runs in sandbox mode, whatever the agent sends, and every
write tool's answer carries `"simulated": true`, so neither you nor the agent can mistake
it for a real change. Read tools return your real data. When the integration works,
replace the token; the calls stay the same. Simulation is fixed when the token is
created and cannot be switched off later.

## Privacy

The server acts strictly on the account the token belongs to and returns only that
account's data. What an MCP client sends to a model, and what its operator does with
it, is between you and that client — nothing about your portfolio leaves ELITEDOMAINS
until an agent you configured asks for it. See our
[privacy policy](https://elitedomains.com/datenschutz).

## Support

- **Questions about the server or the API** — [contact us](https://elitedomains.com/kontakt),
  or use the chat in the app; we answer our support ourselves.
- **Bugs and feature requests** — open an issue in this repository.
- **API reference** — [app.elitedomains.com/docs](https://app.elitedomains.com/docs),
  MCP section: [MCP Server (AI Agents)](https://app.elitedomains.com/docs#mcp-server-ai-agents).

## ELITEDOMAINS

[Home](https://elitedomains.com) ·
[Prices](https://elitedomains.com/preise) ·
[Marketplace](https://elitedomains.com/marktplatz) ·
[Sell domains](https://elitedomains.com/domains-verkaufen) ·
[Backorder](https://elitedomains.com/de-catcher) ·
[AuthInfo2](https://elitedomains.com/auth-info-2-code) ·
[FAQ](https://elitedomains.com/faq) ·
[Changelog](https://elitedomains.com/changelog) ·
[About us](https://elitedomains.com/about) ·
[Contact](https://elitedomains.com/kontakt) ·
[Imprint](https://elitedomains.com/impressum) ·
[Privacy](https://elitedomains.com/datenschutz) ·
[Terms](https://elitedomains.com/agb)

---

<sub>Generated from the live tool catalogue of the ELITEDOMAINS MCP server
(version 1.3.0) with `php artisan mcp:docs`. The server itself is
closed-source and hosted by us; this repository only carries its documentation.</sub>
