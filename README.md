# NavDurga Ticket Scanner

### QR-Based Event Ticketing & Entry Validation System

A full-stack event ticket management and QR-based entry verification system developed for **Nav Durga Raas Dandiya 2026**.

The application digitizes event entry management through unique QR codes, database-backed ticket validation, automated ticket generation, and configurable scan limits. It is designed to reduce manual verification, prevent unauthorized ticket reuse, and streamline attendee check-in.

---

## Key Features

- **Real-Time QR Scanning** — Camera-based ticket scanning directly from mobile devices.
- **Duplicate Entry Prevention** — Rejects tickets that have exhausted their permitted scan limits.
- **Concurrent Scan Handling** — Optimistic concurrency control with retry mechanisms to handle simultaneous ticket scans.
- **Bulk Ticket Generation** — Automated generation of unique ticket codes and QR tokens.
- **PDF Ticket Export** — Printable A4 PDF documents containing 12 QR tickets per page.
- **Multiple Ticket Categories** — Independent management of Single and Couple entry passes.
- **Configurable Scan Limits** — Supports legacy two-scan tickets and fresh single-use tickets.
- **Ticket Statistics API** — Retrieves ticket counts and usage statistics.
- **Camera Flashlight Control** — Supports flashlight functionality on compatible devices.
- **Responsive Interface** — Mobile-friendly scanning experience for event entry personnel.

---

## Tech Stack

| Technology | Purpose |
|---|---|
| Next.js 16 | Full-stack application framework |
| React 19 | User interface |
| TypeScript | Type-safe development |
| Tailwind CSS 4 | Styling and responsive design |
| PostgreSQL | Relational database |
| Supabase | Database integration |
| QRCode Decode Ultra | QR code scanning |
| QRCode | QR code generation |
| PDF-Lib | Printable PDF generation |
| Node.js Crypto | Unique ticket token generation |
| REST API | Client-server communication |

---

## System Architecture

```text
Mobile / Desktop Client
          |
          v
   Next.js Application
          |
          v
      REST API
          |
          v
   Ticket Validation
          |
          v
 Supabase / PostgreSQL
          |
          v
   Validation Response
```

## Ticket Validation Workflow

1. Event personnel scan an attendee's QR code.
2. The QR token is submitted to the ticket validation API.
3. The backend retrieves the corresponding ticket from the database.
4. The current scan count is compared against the permitted scan limit.
5. A conditional database update records the successful scan.
6. The system returns an accepted, exhausted, invalid, or error response.
7. Tickets exceeding their permitted scan limit are rejected.

The validation API implements conditional updates and retry logic to mitigate race conditions when multiple scanners process the same ticket simultaneously.

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/tickets/scan` | Validate and record ticket entry |
| POST | `/api/tickets/generate` | Generate an initial ticket batch |
| GET | `/api/tickets/pdf` | Generate printable QR ticket PDFs |
| GET | `/api/tickets/stats` | Retrieve ticket statistics |
| GET | `/api/test-db` | Test database connectivity |
| GET | `/api/test-admin-db` | Test admin database connectivity |

### PDF Generation Examples

Generate 100 Single tickets:

```text
/api/tickets/pdf?single=100
```

Generate 100 Couple tickets:

```text
/api/tickets/pdf?couple=100
```

Generate a fresh batch of 100 single-use tickets:

```text
/api/tickets/pdf?single=100&newSet=1
```

---

## Project Structure

```text
NavDurga-TicketScanner/
├── public/
├── src/
│   ├── app/
│   │   ├── admin/
│   │   │   ├── scanner/
│   │   │   └── tickets/
│   │   ├── api/
│   │   │   └── tickets/
│   │   │       ├── generate/
│   │   │       ├── pdf/
│   │   │       ├── scan/
│   │   │       └── stats/
│   │   ├── ticket/
│   │   ├── layout.tsx
│   │   └── page.tsx
│   ├── components/
│   │   ├── scanner/
│   │   └── ticket/
│   ├── data/
│   └── lib/
│       ├── supabase.ts
│       └── supabase-admin.ts
├── package.json
├── next.config.ts
├── tsconfig.json
└── README.md
```

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/anirudhsonawane/NavDurga-TicketScanner.git
cd NavDurga-TicketScanner
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env.local` file in the project root.

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_publishable_key
SUPABASE_SECRET_KEY=your_secret_key
```

Configure the required PostgreSQL tables in your Supabase project. The repository currently contains both legacy and category-specific ticket storage implementations.

Keep the Supabase secret key server-side and never commit environment credentials to GitHub.

### 4. Start the development server

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

### 5. Production build

```bash
npm run build
npm start
```

---

## Engineering Concepts Implemented

- Full-stack application development
- REST API design
- Relational database integration
- Optimistic concurrency control
- Race condition mitigation
- Unique token generation
- Server-side ticket validation
- Error handling and retry mechanisms
- Automated document generation
- Backward compatibility
- Browser camera and media APIs

---

## Real-World Applications

The system can be adapted for:

- Concerts and music festivals
- Cultural events
- College festivals
- Corporate conferences
- Exhibitions
- Private events
- Workshops and seminars

---

## Future Enhancements

- Role-based administrator authentication
- Unified ticket database architecture
- Automated database migrations
- Multi-event management
- Multi-gate attendance tracking
- Live analytics dashboard
- Offline ticket verification
- Automated integration and concurrency testing
- Payment gateway integration

---

## Author

**Anirudh Sonawane**

GitHub: [@anirudhsonawane](https://github.com/anirudhsonawane)

---

Built to solve real-world event entry management challenges through full-stack software engineering.
