# ABC Academic - Global Academic Search Platform

## Overview

ABC Academic is a comprehensive academic search platform that provides access to millions of scholarly articles from over 25 global academic sources. The application is built as a full-stack web application with a React frontend and Express backend, featuring advanced search capabilities, AI-powered tutoring, multilingual translation, user favorites, bookmarks, and integration with multiple academic databases including PubMed, IEEE, Scopus, arXiv, SpringerLink, and Web of Science.

## User Preferences

Preferred communication style: Simple, everyday language.

## Recent Major Updates (August 2025)

### ✅ Expanded Academic Categories
- Extended from 5 to 26 specialized academic categories
- Complete coverage: Medicine, Engineering, Psychology, Law, Economics, Physics, Chemistry, Biology, Computer Science, Mathematics, Education, Social Sciences, Environmental, Humanities, Art, Earth Sciences, Agriculture, Architecture, Astronomy, Business, Communications, Linguistics, Philosophy, Political Science, Public Health
- Enhanced category-specific search filtering and user interface
- Sample articles covering all categories with authentic academic content

### ✅ AI Tutor Integration
- Intelligent academic assistant with contextual responses
- Multi-intent classification: search assistance, concept explanation, recommendation, translation support
- Category-specific expertise and terminology knowledge
- Conversational interface with session memory and context awareness
- Quick action buttons for common academic tasks

### ✅ Advanced Translation Engine
- Support for 35+ languages including major academic languages
- Academic glossaries for specialized terminology translation
- Category-specific translation with domain expertise
- Formatting preservation for academic documents
- Professional translation interface with swap languages functionality

### ✅ Enhanced User Interface
- Modern responsive design with Spanish language interface
- Collapsible category grid with visual icons
- Integrated AI tools accessible from header navigation
- Modal-based tutor and translator interfaces
- Improved article cards with comprehensive metadata

### ✅ File Translation Capability
- Complete file translation system like DeepL
- Support for multiple formats: PDF, DOCX, DOC, PPTX, TXT, HTML, RTF
- Drag-and-drop file upload with 10MB size limit
- Real-time translation progress indicators
- Automatic file format detection and validation
- Download translated content functionality
- Professional tabbed interface for text vs. file translation

## System Architecture

### Frontend Architecture
The client-side is built using modern React with TypeScript, utilizing a component-based architecture:

- **Framework**: React 18 with TypeScript for type safety and modern development patterns
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack React Query for server state management and caching
- **Styling**: Tailwind CSS with shadcn/ui component library for consistent, accessible UI components
- **Build Tool**: Vite for fast development and optimized production builds
- **UI Components**: Radix UI primitives wrapped in custom styled components for accessibility and consistency

### Backend Architecture
The server-side follows a RESTful API pattern with Express.js:

- **Runtime**: Node.js with TypeScript for type safety across the entire stack
- **Framework**: Express.js for HTTP server and API routing
- **Data Storage**: Dual storage implementation with in-memory storage for development and Drizzle ORM with PostgreSQL for production
- **API Design**: RESTful endpoints for article search, user favorites, and bookmarks
- **Development**: Hot module replacement and Vite integration for seamless development experience

### Database Design
The application uses PostgreSQL with Drizzle ORM for type-safe database operations:

- **Users Table**: Stores user authentication information with UUID primary keys
- **Articles Table**: Comprehensive article metadata including title, authors (JSON array), journal, citations, abstract, DOI, category, source, language, and access type
- **User Favorites**: Many-to-many relationship between users and articles for favorite tracking
- **User Bookmarks**: Similar structure for bookmark functionality
- **Tutor Conversations**: Stores AI tutor chat history with intent classification and session management
- **Translations**: Tracks translation history with source/target languages and category context
- **Schema Validation**: Zod integration with Drizzle for runtime type validation

### Search and Filtering System
Advanced search capabilities with multiple filter options:

- **Multi-source Search**: Integration with 25+ academic databases
- **Expanded Categories**: 26 specialized academic disciplines with comprehensive coverage
- **Advanced Filters**: Date range, language, access type, and category-specific filtering
- **AI-Enhanced Search**: Intelligent query analysis and suggestions via AI tutor
- **Sorting Options**: Relevance, citation count, publication date, and more
- **Pagination**: Server-side pagination for efficient data loading
- **Real-time Search**: Debounced search with loading states and error handling

### Authentication and Session Management
Basic user management system with room for expansion:

- **User Storage**: PostgreSQL with Drizzle ORM
- **Session Handling**: Connect-pg-simple for PostgreSQL-based session storage
- **Development Mode**: Mock user system for development and testing

### Performance Optimizations
Several architectural decisions made for optimal performance:

- **Caching Strategy**: React Query for intelligent client-side caching with stale-while-revalidate patterns
- **Build Optimization**: Vite for fast builds with code splitting and tree shaking
- **Database Queries**: Optimized with proper indexing on search fields and foreign keys
- **Component Architecture**: Lazy loading and code splitting for reduced initial bundle size

### Development Experience
Architecture designed for developer productivity:

- **Type Safety**: End-to-end TypeScript with shared types between client and server
- **Hot Reloading**: Vite integration with Express for instant development feedback
- **Error Handling**: Comprehensive error boundaries and API error handling
- **Testing Ready**: Structure supports easy addition of testing frameworks

### AI and Translation Services
Modern intelligent capabilities for enhanced user experience:

- **AI Tutor Service**: Context-aware academic assistant with multi-domain expertise
- **Translation Engine**: Professional-grade academic translation with terminology preservation
- **Intent Classification**: Natural language understanding for user queries
- **Session Management**: Conversational context and memory for personalized assistance
- **Specialized Glossaries**: Domain-specific terminology databases for accurate translations

## External Dependencies

### Database Services
- **Neon Database**: Serverless PostgreSQL provider for production database hosting
- **Drizzle ORM**: TypeScript ORM for database operations and schema management
- **connect-pg-simple**: PostgreSQL session store for Express sessions

### UI and Frontend Libraries
- **shadcn/ui**: Comprehensive React component library built on Radix UI primitives
- **Radix UI**: Accessible, unstyled UI primitives for building custom components
- **Tailwind CSS**: Utility-first CSS framework for styling
- **TanStack React Query**: Data fetching and caching library for React
- **Wouter**: Minimalist routing library for React applications
- **Lucide Icons**: Icon library for consistent iconography

### Development and Build Tools
- **Vite**: Next-generation build tool and dev server
- **TypeScript**: Static type checking for JavaScript
- **Replit Integration**: Development environment optimizations and error overlays
- **ESBuild**: Fast JavaScript bundler for production builds

### Academic Data Sources
The platform integrates with multiple academic databases:
- **PubMed**: Medical and life sciences literature (32M articles)
- **IEEE Xplore**: Engineering and technology papers (5M documents)
- **Scopus**: Abstract and citation database (80M records)
- **arXiv**: Physics, mathematics, and computer science preprints (2M preprints)
- **SpringerLink**: Scientific, technical, and medical content (13M documents)
- **Web of Science**: Citation indexing service (171M records)

### Runtime and Server Dependencies
- **Express.js**: Web application framework for Node.js
- **Node.js**: JavaScript runtime environment
- **Date-fns**: Date utility library for JavaScript
- **Zod**: TypeScript-first schema validation library
- **Class Variance Authority**: Utility for managing component variants