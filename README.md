# Interview Exercise: Real-Time AI Support Ticket Management Platform

## Objective

Build a web application platform where users can submit tickets via a form and an AI chatbot. The AI classifies each ticket, assigns a priority, and suggests a response — all reflected on the dashboard in real time.

The chatbot uses uploaded knowledge sources to ground its answers, and converts each conversation into a ticket automatically. A page tracks all chatbot-generated tickets separately.

---

## Technical Requirements

### Frontend

- React dashboard
- Ticket submission form
- Ticket list and details view
- AI chat widget for submitting issues via conversation
- A page showing all tickets generated from the AI chatbot
- Knowledge source management UI (upload and list documents)

### Backend

- Python (FastAPI) or Node.js (Express/NestJS)
- REST API endpoints
- On chat submit: generate a summary from the conversation and create a support ticket through the existing AI processing pipeline
- Knowledge source ingestion: accept uploaded documents (PDF, TXT, MD), parse and index their content so the AI can reference them during chat

### Database

- PostgreSQL or other from your choice
- Store users, tickets, AI classification results, and uploaded knowledge sources

### Authentication _(keep it simple)_

- OAuth2 or JWT authentication
- Protected API routes
- User login and registration

### Real-Time Processing

When a ticket is created:

1. Save ticket to PostgreSQL / Database
2. Process AI classification asynchronously
3. Store classification results
4. Push updates to connected clients

### DevOps

- Dockerized application
- GitHub Actions pipeline for:
  - Linting
  - Testing
  - Building Docker images

### AI Chatbot

A chat interface powered by an AI model of your choice

- Users describe their issue through a conversation with the AI
- The AI answers using uploaded knowledge sources as context, grounding responses in your documentation before falling back to general knowledge
- When the user submits, the AI generates a summary of the chat and creates a support ticket with title, description, category, and priority already populated
- The generated ticket appears on the history page with status, category, priority, and a link to the full detail

### Knowledge Sources

- Admins can upload documents (PDF, TXT, Markdown) through the dashboard
- Uploaded content is parsed and stored so the AI can retrieve relevant sections during chat
- The knowledge source list should be visible and manageable (upload, view, delete)

### Twilio

- Apply any Twilio tool / resource to this stack based in your creativity

### Others

- You may extend or enhance this stack with add-ons as you wish, but you will need to justify their use

---

### Instructions & Submission

- Getting started

1. Clone this repository.
2. Create a new public GitHub repository under your own GitHub account.
3. Push your work to your repository while preserving commit history.
4. Use the provided repository only as the starting point of the exercise.

- While working on the exercise:

5. Commit your work regularly with meaningful commit messages.
6. Follow a GitHub Flow workflow (feature branches + pull requests into your main branch where practical).
7. Feel free to improve the architecture if you believe it adds value. Document your reasoning.
8. If possible, deploy the application for showcase.

- Considerations:

9. We do not expect a production-ready product.
10. We want to see standards / best practices.
11. We expect multiple and meaningful commits (not a single final commit)
12. We want to see architecture decisions and tradeoffs
13. Show your creativity and focus on your tech skills, you can adjust and adjust parts.
14. Include a DOCS.md file with your thoughts and decisions on this project.
