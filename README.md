# ChatBot SaaS - Production-Ready MERN Stack Platform

A complete, production-grade SaaS platform for building and deploying intelligent chatbots with RAG (Retrieval-Augmented Generation) capabilities, built with the MERN stack, TypeScript, and modern best practices.

## 🚀 Features

### Core Platform
- **Multi-tenant SaaS** with organizations and role-based access control
- **Up to 5 AI assistants** per organization with TEXT/VOICE/VIDEO support
- **RAG-powered responses** using OpenAI + Pinecone for intelligent conversations
- **Embeddable chat widget** with CORS validation and session management
- **Background job processing** with BullMQ for knowledge base rebuilding
- **Real-time analytics** and conversation management
- **JWT authentication** with refresh token rotation

### Technical Stack
- **Frontend**: React 18 + Vite + TypeScript + Tailwind CSS + shadcn/ui
- **Backend**: Node.js + Express + TypeScript + MongoDB + Redis
- **AI/ML**: OpenAI GPT-4o-mini + text-embedding-ada-002 + Pinecone vector database
- **Queue System**: BullMQ with Redis for background job processing
- **Email**: Resend with React Email templates
- **Authentication**: JWT with access/refresh token pattern
- **Validation**: Zod schemas throughout the stack
- **Deployment**: Docker Compose for local development

## 📁 Project Structure

```
/
├── apps/
│   ├── api/                 # Express API server + workers
│   ├── web/                 # React admin dashboard
│   └── widget/              # Embeddable chat widget
├── packages/
│   ├── types/               # Shared TypeScript types
│   ├── rag/                 # RAG utilities (chunking, embeddings, retrieval)
│   ├── emails/              # Email templates (React Email)
│   └── config/              # Shared configurations
├── docker/                  # Docker configurations
└── docker-compose.yml       # Local development setup
```

## 🛠 Quick Start

### Prerequisites
- Node.js 20+
- pnpm 8+
- Docker & Docker Compose
- MongoDB (or use Docker)
- Redis (or use Docker)

### Environment Setup

1. **Clone and install dependencies:**
```bash
git clone <repository>
cd chatbot-saas
pnpm install
```

2. **Set up environment variables:**

Copy the example files and fill in your API keys:
```bash
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env
```

**Required API Keys:**
- OpenAI API key for chat completions and embeddings
- Pinecone API key and environment for vector storage
- Resend API key for email notifications

3. **Start with Docker Compose:**
```bash
pnpm docker:up
```

This starts:
- MongoDB on port 27017
- Redis on port 6379
- API server on port 4000
- Web dashboard on port 3000
- Background workers for job processing

4. **Seed demo data:**
```bash
pnpm seed
```

5. **Access the application:**
- **Admin Dashboard**: http://localhost:3000
- **API Documentation**: http://localhost:4000/docs
- **Demo Credentials**: demo@example.com / demo123456

## 🏗 Architecture Overview

### Authentication & Authorization
- JWT-based authentication with access/refresh token rotation
- Role-based access control (Owner, Admin, Member, Viewer)
- Multi-tenant architecture with organization-scoped data

### RAG Pipeline
1. **Knowledge Ingestion**: Text/URL/File content is chunked using tiktoken
2. **Embedding Generation**: OpenAI text-embedding-ada-002 creates vector representations
3. **Vector Storage**: Pinecone stores embeddings with metadata (namespace per assistant)
4. **Retrieval**: Semantic search finds relevant context for user queries
5. **Generation**: OpenAI GPT-4o-mini generates responses with retrieved context

### Background Processing
- **Build Queue**: Processes knowledge base updates and rebuilds vector indices
- **Email Queue**: Handles transactional emails (invites, notifications, build completion)
- **Retry Logic**: Exponential backoff with dead letter handling
- **Monitoring**: Job status tracking and error reporting

### Widget System
- **Dynamic Script Generation**: Customized widget code per assistant
- **CORS Validation**: Origin checking against allowed domains
- **Session Management**: Anonymous visitor tracking with UUID
- **Real-time Chat**: WebSocket-like experience with Server-Sent Events

## 📊 Data Models

### Core Entities
- **Users**: Authentication, profile, organization membership
- **Organizations**: Multi-tenant containers with member management
- **Assistants**: AI chatbot configurations with knowledge bases
- **Sessions**: Visitor conversation tracking with lead scoring
- **Messages**: Individual chat messages with RAG context
- **Build Jobs**: Knowledge base processing status and statistics

### Key Relationships
- Organizations contain multiple Users and Assistants
- Assistants have many Sessions and Messages
- Messages reference RAG context (retrieved document IDs and scores)
- Build Jobs track knowledge base processing for Assistants

## 🔧 Development

### Running Locally
```bash
# Start all services
pnpm dev

# Or run individually
pnpm --filter api dev        # API server
pnpm --filter web dev        # React dashboard
pnpm --filter api workers   # Background workers
```

### Building for Production
```bash
pnpm build                   # Build all packages
pnpm --filter api build     # Build API only
pnpm --filter web build     # Build web dashboard
```

### Testing
```bash
pnpm test                    # Run all tests
pnpm --filter api test      # API tests only
```

## 🚀 Deployment

### Docker Production
```bash
# Build production images
docker compose -f docker-compose.prod.yml build

# Deploy
docker compose -f docker-compose.prod.yml up -d
```

### Environment Variables (Production)
```bash
# Security
JWT_ACCESS_SECRET=<strong-secret-key>
JWT_REFRESH_SECRET=<strong-secret-key>

# Database
MONGO_URI=mongodb://your-mongo-cluster
REDIS_URL=redis://your-redis-instance

# AI Services
OPENAI_API_KEY=sk-your-openai-key
PINECONE_API_KEY=your-pinecone-key
PINECONE_ENVIRONMENT=your-pinecone-env

# Email
RESEND_API_KEY=re_your-resend-key

# CORS & Security
ALLOWED_ORIGINS=https://yourdomain.com,https://app.yourdomain.com
```

## 📈 Usage Examples

### Creating an Assistant
```typescript
const assistant = await api.post('/assistants', {
  title: 'Customer Support Bot',
  assistantType: ['TEXT'],
  objective: 'Help customers with product questions',
  prompt: 'You are a helpful customer support assistant...',
  knowledgeBase: {
    faq: 'Q: What are your hours? A: We are open 24/7...',
    policies: 'Our return policy allows...'
  },
  widgetAllowedOrigins: ['https://mywebsite.com']
});
```

### Embedding the Widget
```html
<script src="https://your-api.com/widget/bootstrap.js?assistantId=ASSISTANT_ID"></script>
```

### Sending Messages (API)
```typescript
const response = await fetch('/chat/sendMessage', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    assistantId: 'assistant_id',
    message: 'How can I return a product?',
    stream: false
  })
});
```

## 🧪 Testing

The platform includes comprehensive testing:

### Acceptance Criteria ✅
1. **Multi-tenant Setup**: Create org & user, login, invite members
2. **Assistant Limits**: Enforce 5-assistant limit per organization
3. **Knowledge Processing**: Add KB content, rebuild, process with RAG
4. **Widget Integration**: CORS validation, chat functionality, session tracking
5. **RAG Functionality**: Context retrieval, response generation, context storage
6. **Analytics**: Session tracking, message analytics, intent categorization
7. **Authentication**: Token rotation, role-based access, org scoping
8. **Rate Limiting**: Chat throttling, error handling, structured logging
9. **Docker Deployment**: One-command local setup with all services
10. **End-to-End Flows**: Complete user journeys from signup to deployment

### Test Coverage
- Unit tests for core business logic
- Integration tests for API endpoints
- E2E tests for critical user flows
- Widget functionality testing
- RAG pipeline validation

## 🔒 Security

- **Input Validation**: Zod schemas on all endpoints
- **Rate Limiting**: Configurable limits per endpoint type
- **CORS Protection**: Origin validation for widget embedding
- **JWT Security**: Short-lived access tokens with refresh rotation
- **SQL Injection Prevention**: Mongoose ODM with parameterized queries
- **XSS Protection**: Helmet.js security headers
- **Environment Isolation**: Separate configs for dev/staging/production

## 📚 API Documentation

The API includes OpenAPI/Swagger documentation available at `/docs` when running the server. Key endpoints:

### Authentication
- `POST /auth/register` - Create account with organization
- `POST /auth/login` - Authenticate user
- `POST /auth/refresh` - Refresh access token

### Assistants
- `GET /assistants` - List organization assistants
- `POST /assistants` - Create new assistant
- `PUT /assistants/:id` - Update assistant configuration
- `POST /assistants/:id/build` - Rebuild knowledge base

### Chat
- `POST /chat/sendMessage` - Send message to assistant
- `GET /sessions` - List conversation sessions
- `GET /sessions/:id/messages` - Get conversation transcript

### Analytics
- `GET /analytics/overview` - Dashboard metrics
- `GET /analytics/intents` - Intent analysis

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

- **Documentation**: Check the `/docs` endpoint when running the API
- **Issues**: Open a GitHub issue for bugs or feature requests
- **Discussions**: Use GitHub Discussions for questions and community support

---

Built with ❤️ using modern web technologies and AI-first principles.