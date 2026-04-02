# Scaling Playbook Generator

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

## 📁 Project Structure

```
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

## 🧪 Testing

```bash
# Run tests
npm test

# Run with coverage
npm test -- --coverage

# E2E tests (Playwright)
npm run test:e2e
```

## 🚀 Deployment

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

```bash
# Build static site
npm run build

# Output in ./out
```

## 🤝 Contributing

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
