# dTickets

Event tickets as NFTs on Sui. Anyone can create an event, buyers pay in SUI and get a ticket object in their wallet, and owners can list a ticket for resale or buy one from another owner.

Built in May–June 2025 on Sui testnet.

## What's in the repo

| Folder | What it is |
| --- | --- |
| `contracts/dtickets` | Move package: events, tickets, and resale listings, with 15 unit tests |
| `api` | Indexer that reads the contract's events into SQLite, and a REST API over that data |
| `frontend/dtickets` | Next.js dApp: wallet connection, event list, buying, my tickets, my events, resale market |

## Contract

`contracts/dtickets/sources/dtickets.move` (Move 2024 edition)

Objects:

- `Event`: a shared object with the event's details, price, supply, and tickets sold
- `Ticket`: an owned NFT (`key, store`) that points to its event and has a ticket number
- `ResaleListing`: a shared object that holds a ticket while it is for sale

Functions:

- `create_event`: checks price, supply, and that the start time is in the future and before the end time
- `purchase_ticket`: checks the event isn't sold out and the payment covers the price, pays the organizer, and sends the ticket to any recipient address
- `list_ticket_for_resale`: moves the ticket into a new listing at the seller's price
- `cancel_resale_listing`: only the seller can cancel; the ticket goes back to them
- `purchase_resold_ticket`: pays the seller and sends the ticket to the buyer

Each function emits an event (`EventCreated`, `TicketPurchased`, `TicketListedForResale`, `TicketResaleCancelled`, `TicketResold`), which the indexer reads.

The tests cover input checks, payment checks, sold-out events, buying for another address, and the full resale flow.

```bash
cd contracts/dtickets
sui move test
```

## Indexer and API

`api/` uses Express, Prisma, and SQLite.

- The indexer polls the contract's events every second, writes events, tickets, and listings to the database, and saves a cursor so it resumes where it stopped after a restart.
- The API serves that data to the frontend:
  - `GET /api/events`
  - `GET /api/events/organizer/:address`
  - `GET /api/tickets/owner/:address`
  - `GET /api/resale-tickets`
  - `GET /api/resale-tickets/seller/:address`
  - `GET /health`

## Frontend

`frontend/dtickets/` uses Next.js 15, React 19, `@mysten/dapp-kit`, `@mysten/sui`, TanStack Query, Tailwind CSS, and Radix UI.

- Each contract call has its own mutation in `mutations/`, which builds the transaction, has the wallet sign it, and runs it.
- Buying several tickets puts one `purchase_ticket` call per recipient into a single transaction.
- After a transaction, the app refreshes the affected queries, and it clears cached data when the wallet account changes.
- Event images are uploaded to IPFS through Pinata.

## Running it locally

You need Node.js 18+, pnpm, and the [Sui CLI](https://docs.sui.io/references/cli).

1. Publish the contract to testnet and note the package ID:

   ```bash
   cd contracts/dtickets
   sui client publish
   ```

2. Start the indexer and API (port 3001):

   ```bash
   cd api
   pnpm install
   cp .env.example .env   # set DTICKETS_PACKAGE_ID
   pnpm db:setup:dev
   pnpm dev
   ```

3. Start the frontend (port 3000). Set `NEXT_PUBLIC_DTICKETS_PACKAGE_ID`, `NEXT_PUBLIC_API_ENDPOINT`, `NEXT_PUBLIC_PINATA_JWT`, and `NEXT_PUBLIC_GATEWAY_URL` in `.env.local` first:

   ```bash
   cd frontend/dtickets
   pnpm install
   pnpm dev
   ```

## Notes

- The API, the indexer, and the transaction code (`mutations/`, `useTransactionExecution`) started from Mysten Labs' example dApp code, which I adapted to dTickets. Those files keep Mysten's Apache-2.0 header. The contract and its tests, the database schema, and the frontend pages and components are my own work.
- The code uses Sui's JSON-RPC client. Sui's public full nodes have since turned off JSON-RPC, so running this against public testnet today needs a move to the gRPC or GraphQL client.
