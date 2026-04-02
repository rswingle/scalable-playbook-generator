# Scaling Playbook Generator

<<<<<<< HEAD
An open-source Next.js application that generates structured business scaling playbooks based on questionnaire inputs. Built with Supabase for data persistence and export capabilities for PDF, Markdown, and Notion.

## 🎯 Project Overview

This application helps businesses create customized scaling playbooks through an intuitive multi-step questionnaire. The system generates comprehensive playbooks covering executive summaries, organizational structure, KPIs, processes, and hiring roadmaps.

### Key Features

- **Multi-Step Questionnaire** - Collect business stage, size, industry, revenue, and growth goals
- **Intelligent Generation** - Rule-based playbook generation with optional AI augmentation
- **Multiple Export Formats** - PDF, Markdown, and Notion-compatible formats
- **Form State Persistence** - Progress saved between steps
- **Clean, Responsive UI** - Modern interface built with shadcn/ui
- **Supabase Integration** - Secure data storage with optional authentication

## 🚀 Quick Start

### Prerequisites

- Node.js 18+ installed
- npm or yarn package manager
- Supabase account (free tier works)

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/scalable-playbook-generator.git
cd scalable-playbook-generator

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
```

### Environment Configuration

Create a `.env.local` file with your Supabase credentials:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
```

### Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.
=======
A Next.js static site that generates structured business scaling playbooks based on questionnaire inputs, with Supabase for data persistence.

## 🚀 Overview

This project helps businesses create customized scaling playbooks through an intuitive multi-step questionnaire. The system analyzes your inputs and generates actionable playbooks containing executive summaries, organizational structure suggestions, KPI trackers, process checklists, and hiring roadmaps.

## ✨ Features

- **Multi-Step Questionnaire**: Collect business stage, company size, industry, revenue range, and growth goals
- **Form State Persistence**: Navigate between steps without losing progress
- **Dynamic Playbook Generation**: Rule-based logic with optional AI augmentation
- **Multiple Export Formats**: PDF, Markdown, and Notion-compatible formats
- **Data Persistence**: Supabase backend for storing responses and generated playbooks
- **Responsive UI**: Clean, modern interface that works on all devices
- **Extensible Architecture**: Modular design for easy customization and maintenance

## 🛠️ Tech Stack

- **Frontend**: Next.js 16 (App Router), React 19, TypeScript
- **Styling**: Tailwind CSS, shadcn/ui components
- **Backend**: Supabase (PostgreSQL database, authentication, real-time)
- **PDF Generation**: React-PDF or jsPDF
- **State Management**: React Context API / Zustand
- **Forms**: React Hook Form + Zod validation
- **Export**: Markdown generation, Notion API integration
>>>>>>> refs/remotes/origin/main

## 📁 Project Structure

```
<<<<<<< HEAD
scalable-playbook-generator/
├── app/                      # Next.js app directory
│   ├── questionnaire/        # Multi-step questionnaire flow
│   ├── playbook/            # Generated playbook display
│   └── api/                 # API routes for exports
├── components/              # React components
│   ├── questionnaire/       # Questionnaire UI components
│   ├── playbook/           # Playbook display components
│   └── ui/                 # shadcn/ui components
├── lib/                     # Utility functions
│   ├── supabase/           # Supabase client
│   ├── playbook/           # Playbook generation logic
│   └── export/             # Export functions
├── types/                   # TypeScript types
└── docs/                    # Documentation
```

## 🗄️ Database Schema

The application uses Supabase PostgreSQL with the following tables:

### `responses`
Stores questionnaire responses

```sql
- id: uuid (primary key)
- created_at: timestamp
- business_stage: text
- company_size: text
- industry: text
- revenue_range: text (optional)
- growth_goals: text[]
```

### `playbooks`
Stores generated playbooks

```sql
- id: uuid (primary key)
- response_id: uuid (foreign key)
- created_at: timestamp
- content: jsonb
- executive_summary: text
- org_structure: jsonb
- kpi_templates: jsonb
- process_checklists: jsonb
- hiring_roadmap: jsonb
```

## 🔄 Data Flow

1. **Questionnaire Flow**
   - User completes multi-step form
   - State persisted in localStorage + Supabase
   - Progress tracked across sessions

2. **Playbook Generation**
   - Responses processed through rule engine
   - Templates applied based on inputs
   - Structured output generated

3. **Export Process**
   - Playbook data converted to format
   - Client-side PDF generation
   - Markdown/Notion file downloads

## 🎨 Technology Stack

- **Framework**: Next.js 16 (App Router)
- **Styling**: Tailwind CSS + shadcn/ui
- **Database**: Supabase (PostgreSQL)
- **Language**: TypeScript
- **PDF Generation**: jsPDF or react-pdf
- **State Management**: React hooks + localStorage
- **Export**: Custom formatters for PDF/MD/Notion

## 📦 Key Dependencies

```json
{
  "next": "^16.0.0",
  "@supabase/supabase-js": "^2.39.0",
  "react": "^19.0.0",
  "tailwindcss": "^3.4.0",
  "@radix-ui/react-*": "latest", // shadcn/ui components
  "jspdf": "^2.5.1",
  "zustand": "^4.4.0" // Optional: for complex state
}
```

## 🔧 Configuration

### Supabase Setup

1. Create a new project in Supabase
2. Run the SQL schema from `docs/DATABASE_SCHEMA.md`
3. Copy project URL and anon key to `.env.local`
4. Enable Row Level Security (RLS) policies

### Tailwind Configuration

The project uses Tailwind CSS with shadcn/ui theming. Customize colors and fonts in `tailwind.config.ts`.

## 📝 Usage

### Creating a Playbook

1. Navigate to `/questionnaire`
2. Complete each step of the form
3. Submit responses
4. View generated playbook
5. Export in desired format

### API Endpoints

```typescript
POST /api/responses        // Save questionnaire response
GET  /api/responses/[id]    // Get response by ID
POST /api/playbook/generate // Generate playbook from response
GET  /api/playbook/[id]/pdf // Export playbook as PDF
GET  /api/playbook/[id]/md  // Export playbook as Markdown
GET  /api/playbook/[id]/notion // Export playbook for Notion
```
=======
playbook-generator/
├── docs/                          # Design documentation
│   ├── architecture.md           # System architecture overview
│   ├── database-schema.md        # Supabase schema design
│   ├── api-design.md             # API endpoints and contracts
│   ├── components.md             # Component breakdown
│   └── data-flow.md              # Data flow diagrams
├── src/
│   ├── app/                      # Next.js App Router
│   │   ├── (auth)/              # Auth-protected routes
│   │   ├── api/                 # API routes
│   │   ├── questionnaire/       # Multi-step form
│   │   ├── playbook/            # Generated playbook view
│   │   └── layout.tsx
│   ├── components/
│   │   ├── questionnaire/        # Form components
│   │   ├── playbook/            # Playbook display
│   │   ├── export/              # Export functionality
│   │   └── ui/                  # shadcn/ui components
│   ├── lib/
│   │   ├── supabase/            # Supabase client
│   │   ├── generators/          # Playbook generation logic
│   │   ├── exporters/           # Export handlers
│   │   └── utils.ts
│   ├── types/
│   │   ├── questionnaire.ts     # Form data types
│   │   ├── playbook.ts          # Playbook structure
│   │   └── database.ts          # DB schema types
│   └── hooks/
│       ├── use-questionnaire.ts # Form state management
│       └── use-playbook.ts      # Playbook operations
├── supabase/
│   ├── migrations/              # Database migrations
│   ├── functions/               # Edge functions (optional)
│   └── config.toml
├── public/                      # Static assets
├── next.config.ts
├── tailwind.config.ts
└── package.json
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ or 20+
- npm or yarn
- Supabase account

### Installation

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd playbook-generator
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up Supabase**

Create a new project at [supabase.com](https://supabase.com):

```bash
# Run migrations
npx supabase db push

# Link to your project
npx supabase link --project-ref <your-project-ref>
```

4. **Configure environment variables**

Create `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
```

5. **Run development server**
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## 📖 Usage

### Creating a Playbook

1. Navigate to the questionnaire
2. Complete each step:
   - Business Stage (Startup, Growth, Scale)
   - Company Size (1-10, 11-50, 51-200, 200+)
   - Industry (Tech, Retail, Services, etc.)
   - Revenue Range (optional)
   - Growth Goals (checkbox selection)
3. Submit to generate your playbook
4. View and export in your preferred format

### Export Options

- **PDF**: Formatted document with sections and styling
- **Markdown**: Raw .md file for documentation tools
- **Notion**: Direct export to Notion workspace

## 🏗️ Architecture

### System Components

```
┌─────────────┐      ┌──────────────┐      ┌─────────────┐
│  Next.js    │─────▶│  Supabase    │─────▶│  PostgreSQL │
│  Frontend   │      │  Client      │      │  Database   │
└─────────────┘      └──────────────┘      └─────────────┘
       │                                           │
       │                                           │
       ▼                                           ▼
┌─────────────┐                            ┌─────────────┐
│  Playbook   │                            │   Auth &    │
│  Generator  │                            │  RLS Policies│
└─────────────┘                            └─────────────┘
```

### Data Flow

1. **Input**: User completes questionnaire → Form state validated
2. **Storage**: Responses saved to Supabase `responses` table
3. **Generation**: Rule engine applies templates based on inputs
4. **Output**: Structured playbook saved to `playbooks` table
5. **Export**: Formatted for download (PDF/MD/Notion)

For detailed architecture, see [docs/architecture.md](docs/architecture.md)

## 🗄️ Database Schema

### Tables

- **`responses`**: Stores questionnaire submissions
- **`playbooks`**: Generated playbook content
- **`templates`**: Customizable playbook templates
- **`profiles`**: User preferences and settings

See [docs/database-schema.md](docs/database-schema.md) for complete schema.

## 🔌 API Endpoints

### Questionnaire
- `POST /api/questionnaire` - Submit responses
- `GET /api/questionnaire/:id` - Retrieve saved response

### Playbooks
- `POST /api/playbooks/generate` - Generate playbook
- `GET /api/playbooks/:id` - Retrieve playbook
- `GET /api/playbooks/:id/export` - Export playbook

See [docs/api-design.md](docs/api-design.md) for API documentation.

## 🧩 Key Components

### Questionnaire Flow
- `QuestionnaireWizard` - Multi-step form container
- `StepIndicator` - Progress tracking
- `FormStep` - Individual step components
- `FormPersistence` - Auto-save to localStorage/Supabase

### Playbook Display
- `PlaybookViewer` - Main playbook container
- `SectionRenderer` - Renders each playbook section
- `KPITable` - Interactive KPI tracker
- `Checklist` - Process checklist with checkboxes

### Export Handlers
- `PDFExporter` - PDF generation
- `MarkdownExporter` - MD file creation
- `NotionExporter` - Notion API integration

See [docs/components.md](docs/components.md) for component details.
>>>>>>> refs/remotes/origin/main

## 🧪 Testing

```bash
<<<<<<< HEAD
# Run tests
npm test

# Run with coverage
npm test -- --coverage

# E2E tests (Playwright)
npm run test:e2e
```

## 🚀 Deployment
=======
# Unit tests
npm test

# Integration tests
npm run test:integration

# E2E tests
npm run test:e2e
```

## 📦 Deployment
>>>>>>> refs/remotes/origin/main

### Vercel (Recommended)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel
```

### Environment Variables

Set in Vercel dashboard:
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

### Static Export

<<<<<<< HEAD
```bash
# Build static site
npm run build

# Output in ./out
=======
For fully static deployment:

```bash
npm run build
npm run export
>>>>>>> refs/remotes/origin/main
```

## 🤝 Contributing

<<<<<<< HEAD
Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines

- Write clear, descriptive commit messages
- Follow the existing code style
- Add tests for new features
- Update documentation as needed
- Keep components small and focused

## 📄 License

MIT License - see LICENSE file for details

## 🙏 Acknowledgments

- Built with [Next.js](https://nextjs.org/)
- UI components from [shadcn/ui](https://ui.shadcn.com/)
- Backend by [Supabase](https://supabase.com/)

## 📚 Documentation

- [Architecture Overview](./docs/ARCHITECTURE.md)
- [Database Schema](./docs/DATABASE_SCHEMA.md)
- [Component Breakdown](./docs/COMPONENTS.md)
- [Data Flow](./docs/FLOW.md)
- [Implementation Guide](./docs/IMPLEMENTATION_GUIDE.md)

## 🐛 Troubleshooting

### Common Issues

**Problem**: Supabase connection fails
```bash
# Solution: Verify environment variables
echo $NEXT_PUBLIC_SUPABASE_URL
```

**Problem**: PDF generation fails
```bash
# Solution: Clear Next.js cache
rm -rf .next
npm run dev
```

**Problem**: Form state not persisting
```bash
# Solution: Check localStorage availability
# Ensure browser supports localStorage
```

## 📞 Support

For issues and questions:
- Open a GitHub issue
- Check existing documentation in `/docs`
- Review Supabase logs in dashboard

---

Made with ❤️ by the open-source community
=======
Contributions are welcome! Please:

1. Read the [architecture docs](docs/)
2. Check existing issues
3. Create a feature branch
4. Submit a PR with description

## 📝 License

MIT License - see LICENSE file for details

## 🔗 Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Supabase Documentation](https://supabase.com/docs)
- [shadcn/ui Components](https://ui.shadcn.com)
- [Design Documents](./docs/)

## 🙋 Support

For issues, questions, or contributions, please open an issue on GitHub.

---

Built with ❤️ using Next.js and Supabase
>>>>>>> refs/remotes/origin/main
