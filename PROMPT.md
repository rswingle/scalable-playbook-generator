Goal:
Design and scaffold an open-source scaling playbook generator as a Next.js static site with Supabase for storage and optional backend services.

Context:
This project helps users generate structured business scaling playbooks based on questionnaire inputs. Keep the design modular, extensible, and simple to maintain.

Scope:

- Do NOT include business justification, market analysis, or ideation commentary
- Focus only on system design, structure, and implementation approach

Requirements:

1. Frontend (Next.js static site):
   - Multi-step questionnaire collecting:
     - Business stage
     - Company size
     - Industry
     - Revenue range (optional)
     - Growth goals
   - Clean, responsive UI
   - Form state persistence between steps

2. Backend / Data Layer (Supabase):
   - Store user responses
   - Store generated playbooks
   - Optional authentication support

3. Playbook Generation:
   - Convert questionnaire inputs into structured outputs
   - Support rule-based logic first, with optional AI augmentation
   - Output sections:
     - Executive summary
     - Org structure suggestions
     - KPI tracker templates
     - Process checklists
     - Hiring roadmap

4. Export Features:
   - Download as PDF (formatted document with sections)
   - Export as Markdown
   - Export to Notion-compatible format

5. Customization:
   - Allow templates to be modified or extended
   - Keep generation logic modular and configurable

6. Architecture Guidelines:
   - Keep components loosely coupled
   - Separate UI, logic, and data layers
   - Favor simple patterns over over-engineering
   - Ensure maintainability for a solo/small team project

7. Deliverables:
   - High-level architecture overview
   - Suggested folder structure
   - Key components/modules breakdown
   - Data schema for Supabase
   - Flow of data from input → generation → export

8. Success Criteria:
   - User can complete questionnaire end-to-end
   - System generates a structured playbook
   - Export functions work for PDF and Markdown
   - Codebase is understandable and modular

Process:

- First outline the architecture and system design
- Then break down implementation into small modules
- Identify key components and responsibilities
- Highlight any assumptions or simplifications made
