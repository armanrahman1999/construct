# SELISE Blocks Construct - Architecture Documentation

**Version**: Beta  
**Last Updated**: February 2026  
**Framework**: React 19 + TypeScript + Vite

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Build & Development Setup](#build--development-setup)
3. [Folder Structure](#folder-structure)
4. [Routing Architecture](#routing-architecture)
5. [Component Hierarchy](#component-hierarchy)
6. [State Management](#state-management)
7. [Data Fetching & GraphQL](#data-fetching--graphql)
8. [Libraries & Dependencies](#libraries--dependencies)
9. [Styling & Theming](#styling--theming)
10. [Internationalization (i18n)](#internationalization-i18n)
11. [Authentication & Authorization](#authentication--authorization)
12. [Module Development Pattern](#module-development-pattern)
13. [Environment Configuration](#environment-configuration)
14. [Build & Deployment](#build--deployment)

---

## Project Overview

**SELISE Blocks Construct** is a fully functional application blueprint designed to accelerate enterprise application development using the **SELISE Blocks microservices ecosystem**. It provides:

- **Pre-integrated microservices** from SELISE Blocks Cloud
- **Feature-complete modules** (Dashboard, Inventory, Finance, Chat, etc.)
- **Enterprise-grade patterns** following architectural best practices
- **Scalable foundation** for building complex applications
- **Full-stack ecosystem** with optional .NET backend via SELISE Blocks CLI

### Key Characteristics

- **Frontend Framework**: React 19 with TypeScript (strict mode)
- **Build Tool**: Vite (migrated from Create React App for better performance)
- **Package Manager**: npm/pnpm
- **Deployment**: Docker, Azure Static Web Apps, or traditional hosting

---

## Build & Development Setup

### Build System: Vite

The project uses **Vite** as the modern build tool, replacing Create React App for:

✅ **Faster development** - Lightning-fast HMR (Hot Module Replacement)  
✅ **Better performance** - Optimized bundling with ES modules  
✅ **Smaller bundle** - Smarter code splitting  
✅ **Production-ready** - Same config for dev and production  

### Development Commands

```bash
# Start development server (port 3000)
npm run dev          # Vite dev server
npm start            # Alias for dev

# Simulate production domain
npm start:host       # Runs on greatwall.com:3000

# Preview production build
npm run preview       # Preview before deployment

# Linting & Testing
npm run lint         # ESLint validation
npm run lint:fix     # Auto-fix linting issues
npm test             # Jest test suite
npm test:watch       # Watch mode testing
npm test:coverage    # Generate coverage report

# Build for different environments
npm run build        # Production build
npm run build:dev    # Development environment build
npm run build:stg    # Staging environment build
npm run build:prod   # Production environment build
```

### Vite Configuration

```typescript
// Key Vite configs in vite.config.ts
{
  // Path aliases for cleaner imports
  resolve: {
    alias: {
      '@': 'src'  // Use @/path instead of ../../../path
    }
  },
  
  // HMR configuration
  server: {
    port: 3000,
    open: false,
    allowedHosts: true  // Works with all tenants/domains
  },
  
  // Optimized build output
  build: {
    outDir: 'build',      // Same as CRA
    sourcemap: true,
    chunkSizeWarningLimit: 700,
    rollupOptions: {
      manualChunks: {
        vendor: ['react', 'react-dom'],
        router: ['react-router-dom'],
        query: ['@tanstack/react-query'],
        ui: ['@radix-ui/*']
      }
    }
  }
}
```

---

## Folder Structure

### Root Level Organization

```
construct/
├── src/                      # Application source code
├── public/                   # Static assets (favicon, manifest)
├── llm-docs/                 # AI/LLM documentation & guides
├── node_modules/             # Dependencies
├── vite.config.ts            # Vite configuration
├── tsconfig.json             # TypeScript configuration
├── tailwind.config.js        # Tailwind CSS configuration
├── postcss.config.js         # PostCSS configuration
├── package.json              # Project metadata & dependencies
├── Dockerfile                # Docker containerization
├── nginx.conf                # Nginx reverse proxy config
└── staticwebapp.config.json  # Azure Static Web Apps config
```

### Source Directory (`src/`) Detailed Structure

```
src/
├── App.tsx                          # Root App component
├── index.tsx                        # Application entry point
├── vite-env.d.ts                    # Vite environment type definitions
│
├── routes/                          # Routing logic (React Router v7)
│   ├── app-routes.tsx              # Main app routes (protected)
│   ├── auth.route.tsx              # Authentication routes
│   └── route.tsx                   # Legacy/utility routes
│
├── modules/                         # Feature modules (business logic)
│   ├── dashboard/                  # Dashboard feature
│   ├── inventory/                  # Inventory management
│   ├── finance/                    # Financial operations
│   ├── invoices/                   # Invoice management
│   ├── task-manager/               # Task management
│   ├── email/                      # Email/Messaging
│   ├── chat/                       # Chat functionality
│   ├── file-manager/               # File operations
│   ├── activity-log/               # Activity logging
│   ├── big-calendar/               # Calendar scheduling
│   ├── auth/                       # Authentication module
│   ├── iam/                        # Identity & Access Management
│   ├── profile/                    # User profile management
│   └── error-view/                 # Error page templates
│
├── layout/                          # Layout templates
│   ├── main-layout/                # Authenticated user layout (sidebar, header)
│   └── auth-layout/                # Authentication layout (no sidebar)
│
├── components/                      # Reusable components (3-layer hierarchy)
│   ├── core/                       # Business block components
│   │   ├── confirmation-modal/     # Confirmation dialogs
│   │   ├── data-table/             # Data table patterns
│   │   ├── custom-avatar/          # Avatar component
│   │   ├── custom-checkbox/        # Custom checkbox
│   │   ├── app-sidebar/            # Application sidebar
│   │   ├── dynamic-breadcrumb/     # Breadcrumb navigation
│   │   ├── password-input/         # Password input field
│   │   ├── language-selector/      # Language switcher
│   │   └── ...other-core-components
│   │
│   └── ui-kit/                     # Foundation UI components (Radix UI + Tailwind)
│       ├── button/
│       ├── input/
│       ├── form/
│       ├── card/
│       ├── table/
│       ├── dropdown/
│       └── ...other-ui-components
│
├── lib/                             # Utility libraries & clients
│   ├── graphql-client.ts           # GraphQL client (Blocks API)
│   ├── https.ts                    # HTTP client utilities
│   ├── utils.ts                    # General utilities
│   ├── mobile-responsiveness.ts    # Mobile adaptation utilities
│   │
│   ├── api/                        # API service abstractions
│   └── utils/                      # Helper functions
│
├── hooks/                           # React custom hooks
│   ├── use-error-handler.ts        # Error handling hook
│   ├── use-filtered-menu.ts        # Sidebar menu filtering
│   ├── use-language-switcher.ts    # Language switching
│   ├── use-media-query.ts          # Responsive design detection
│   ├── use-toast.ts                # Toast notifications
│   ├── use-user-roles.ts           # Role-based access
│   └── ...other-hooks
│
├── state/                           # State management
│   ├── query-client/               # React Query setup
│   │   ├── hooks.tsx               # Custom query/mutation hooks
│   │   └── index.tsx               # Query client configuration
│   │
│   ├── store/                      # Zustand stores
│   │   └── auth/                   # Authentication store
│   │       ├── guard.tsx           # Route guard component
│   │       └── protected-route.tsx # Protected route wrapper
│   │
│   ├── client-middleware.tsx       # Global client-side middleware
│   └── client-middleware.spec.tsx # Middleware tests
│
├── i18n/                            # Internationalization
│   ├── i18n.ts                     # i18next configuration & utilities
│   ├── language-context.tsx        # Language provider context
│   ├── use-translation-loader.ts   # Translation loader hook
│   └── route-module-map.ts         # Module-to-translation mapping
│
├── styles/                          # Global styling
│   ├── globals.css                 # Global CSS & Tailwind directives
│   └── theme/                      # Theme system
│       ├── theme-provider.tsx      # Theme context provider (light/dark)
│       └── utils/                  # Theme utility functions
│
├── constant/                        # Application constants
│   ├── auth-public-routes.ts       # Unprotected route definitions
│   ├── auth.ts                     # Authentication config
│   ├── modules.constants.ts        # Module metadata
│   ├── roles-permissions.ts        # RBAC configuration
│   ├── sidebar-menu.ts             # Sidebar menu structure
│   └── sso.ts                      # Single Sign-On config
│
├── types/                           # Global TypeScript types
│   ├── user.type.ts                # User interface definitions
│   ├── images.d.ts                 # Image import type definitions
│   └── ...other-global-types
│
├── models/                          # Data models
│   └── sidebar.ts                  # Sidebar data structure
│
└── assets/                          # Static assets
    └── images/                     # Image files
```

### Module Structure Pattern

Each feature module follows this consistent pattern:

```
modules/[module-name]/
├── pages/                          # Page components
│   ├── [page-name]/
│   │   ├── [page-name].tsx        # Main page component
│   │   └── [page-name].spec.tsx   # Page tests
│   └── index.ts                   # Page exports
│
├── component/                      # Module-specific UI components
│   ├── [component-name]/
│   │   ├── [component-name].tsx   # Component implementation
│   │   └── [component-name].spec.tsx # Component tests
│   ├── advance-data-table/        # Custom table for this module
│   └── index.ts                   # Component exports
│
├── graphql/                        # GraphQL queries & mutations
│   ├── queries.ts                 # GraphQL query definitions
│   ├── mutations.ts               # GraphQL mutation definitions
│   └── index.ts                   # GraphQL exports
│
├── hooks/                          # Module-specific hooks
│   ├── use-[feature-name].ts      # Custom hooks
│   └── index.ts                   # Hook exports
│
├── services/                       # Business logic
│   ├── [service-name].ts          # Service implementation
│   └── index.ts                   # Service exports
│
├── types/                          # Module TypeScript types
│   ├── [entity-name].ts           # Entity interfaces
│   └── index.ts                   # Type exports
│
└── index.ts                        # Module public API (exports pages)
```

---

## Routing Architecture

### Router Setup

The application uses **React Router v7** with a hierarchical route structure:

```typescript
// App.tsx - Root setup
<BrowserRouter>
  <QueryClientProvider>
    <LanguageProvider>
      <AppRoutes />
    </LanguageProvider>
  </QueryClientProvider>
</BrowserRouter>
```

### Route Hierarchy

#### Authentication Routes (`src/routes/auth.route.tsx`)

```typescript
// Unprotected routes under /
/login                    // Sign in page
/oidc                     // OIDC callback
/signup                   // Register new account
/sent-email              // Email sent confirmation
/activate                // Account activation
/resetpassword           // Password reset
/success                 // Activation success
/activate-failed         // Activation failure
/forgot-password         // Forgot password form
/verify-mfa              // MFA verification
```

#### Protected Routes (`src/routes/app-routes.tsx`)

All routes below require authentication via `<Guard>` component:

```typescript
/dashboard               // Main dashboard (default landing)
/profile                 // User profile
/inventory               // Inventory list
/inventory/add          // Create new inventory
/inventory/:itemId      // Inventory details
/activity-log            // Activity log
/timeline                // Timeline view (admin only)
/mail                    // Email inbox
/mail/:category          // Email by category
/mail/:category/:labels/:emailId  // Email with labels
/identity-management     // User management (admin)
/task-manager            // Task management
/chat                    // Chat interface (admin only)
/invoices                // Invoice list
/invoices/create-invoice // Create invoice
/invoices/:invoiceId/edit // Edit invoice
/invoices/:invoiceId     // Invoice details
/file-manager/my-files   // User's files
/file-manager/shared-files // Shared files
/file-manager/trash      // Deleted files
/calendar                // Calendar scheduling
```

### Route Protection Mechanisms

#### 1. Guard Component
Protects entire layout from unauthenticated access:

```typescript
<Guard>
  <MainLayout /> {/* All child routes require auth */}
</Guard>
```

#### 2. ProtectedRoute Component
Fine-grained role-based protection:

```typescript
<Route 
  path="/finance" 
  element={
    <ProtectedRoute roles={['admin']}>
      <FinancePage />
    </ProtectedRoute>
  } 
/>
```

#### 3. Sidebar Menu Filtering
Dynamically shows/hides menu items based on user roles and permissions.

### Default Redirect

- **Root path** (`/`) → Redirects to `/dashboard`
- **File manager** (`/file-manager`) → Redirects to `/file-manager/my-files`
- **Unknown paths** (`*`) → Redirects to `/404`

### Layout Components

#### AuthLayout
- Used for all authentication routes
- No sidebar, minimal header
- Clean, focused authentication UX

#### MainLayout
- Used for all protected routes
- Includes sidebar navigation
- Top header with user menu
- Responsive mobile view with hamburger menu

---

## Component Hierarchy

SELISE Blocks Construct follows a **strict 3-layer component hierarchy**:

### Layer 1: Feature Components (Business Solutions)
**Location**: `src/modules/*/component/`

- **Purpose**: Complete business solutions for a specific feature
- **Scope**: High-level, feature-specific components
- **Example**: `AdvanceDataTable` (feature-level data table with business logic)
- **Characteristics**:
  - Contain business logic
  - Handle module-specific state
  - Use module hooks and services
  - Can be imports from other features

### Layer 2: Block Components (Reusable Patterns)
**Location**: `src/components/core/`

- **Purpose**: Reusable business patterns & common UI blocks
- **Scope**: Cross-feature patterns
- **Examples**:
  - `ConfirmationModal` - Consistent confirmation dialogs
  - `DataTableColumnHeader` - Sortable column headers
  - `CustomAvatar` - Avatar display with fallback
  - `DynamicBreadcrumb` - Navigation breadcrumbs
  - `LanguageSelector` - Language switcher
  - `PasswordInput` - Password field with strength indicator
  - `ErrorAlert` - Consistent error display
- **Characteristics**:
  - Minimal business logic
  - Highly reusable across modules
  - Accept customization via props
  - Share common patterns

### Layer 3: UI Components (Foundation Design System)
**Location**: `src/components/ui-kit/`

- **Purpose**: Foundation design system (Radix UI + Tailwind)
- **Scope**: Low-level, unstyled/lightly styled components
- **Examples**:
  - `Button` - Base button component
  - `Input` - Form input field
  - `Card` - Card container
  - `Table` - HTML table wrapper
  - `Dialog` - Modal dialog base
  - `Dropdown` - Dropdown menu
  - `Form` - React Hook Form wrapper
- **Characteristics**:
  - No business logic
  - Highly composable
  - Built on Radix UI primitives
  - Styled with Tailwind CSS

### Usage Pattern

✅ **DO**: Reuse existing components from the hierarchy

```typescript
// Use existing Block Component
import { ConfirmationModal } from 'components/core';
import { DataTableColumnHeader } from 'components/core/data-table';

// Use existing UI Components
import { Button } from 'components/ui-kit/button';
import { Card } from 'components/ui-kit/card';
```

❌ **DON'T**: Create custom implementations of existing patterns

```typescript
// ❌ BAD: Creating custom modal when ConfirmationModal exists
const MyCustomModal = () => { /* ... */ }

// ✅ GOOD: Use existing modal and customize with props
<ConfirmationModal 
  title="Delete Item"
  description="Are you sure?"
  onConfirm={handleDelete}
/>
```

---

## State Management

SELISE Blocks Construct uses a **hybrid state management approach**:

### 1. Server State: TanStack Query (React Query)

**Purpose**: Manage data from SELISE Blocks API  
**Location**: `src/state/query-client/`

#### Query Client Setup

```typescript
// Query client with standard configuration
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: 1,
      staleTime: 1000 * 60 * 5,  // 5 minutes
    },
  },
});

<QueryClientProvider client={queryClient}>
  {/* App */}
</QueryClientProvider>
```

#### Custom Hooks Pattern

```typescript
// useGlobalQuery - for fetching data
export const useGlobalQuery = <T>(
  key: string[],
  queryFn: () => Promise<T>,
  options?: UseQueryOptions<T>
) => {
  return useQuery({
    queryKey: key,
    queryFn,
    ...options,
  });
};

// useGlobalMutation - for modifying data
export const useGlobalMutation = <TData, TVariables>(
  mutationFn: (variables: TVariables) => Promise<TData>,
  options?: UseMutationOptions<TData, Error, TVariables>
) => {
  return useMutation({
    mutationFn,
    ...options,
  });
};
```

#### Usage Example

```typescript
// Module hook using global query
export const useInventoryList = (page: number) => {
  return useGlobalQuery(
    ['inventory', page],
    () => graphqlClient.query({
      query: GET_INVENTORY_QUERY,
      variables: { page }
    })
  );
};

// Component usage
const InventoryPage = () => {
  const { data, isLoading, error } = useInventoryList(1);
  
  if (isLoading) return <LoadingOverlay />;
  if (error) return <ErrorAlert message={error.message} />;
  
  return <InventoryTable data={data} />;
};
```

### 2. Client State: Zustand

**Purpose**: Manage UI state and application-wide client state  
**Location**: `src/state/store/`

#### Authentication Store Example

```typescript
// store/auth/store.ts
import { create } from 'zustand';

interface AuthStore {
  user: User | null;
  isAuthenticated: boolean;
  setUser: (user: User) => void;
  logout: () => void;
}

export const useAuthStore = create<AuthStore>((set) => ({
  user: null,
  isAuthenticated: false,
  setUser: (user) => set({ user, isAuthenticated: true }),
  logout: () => set({ user: null, isAuthenticated: false }),
}));
```

#### Usage in Components

```typescript
const ProfileMenu = () => {
  const { user, logout } = useAuthStore();
  
  return (
    <div>
      <p>Welcome, {user?.name}</p>
      <button onClick={logout}>Logout</button>
    </div>
  );
};
```

### 3. Form State: React Hook Form

**Purpose**: Manage form state and validation  
**Location**: Used in every form component

```typescript
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

// Define validation schema
const formSchema = z.object({
  name: z.string().min(2, "Name must be at least 2 characters"),
  email: z.string().email("Invalid email address"),
});

// Use in component
const MyForm = () => {
  const form = useForm({
    resolver: zodResolver(formSchema),
    defaultValues: { name: '', email: '' },
  });

  const onSubmit = (data) => {
    // Handle form submission
    console.log(data);
  };

  return (
    <form onSubmit={form.handleSubmit(onSubmit)}>
      {/* Form fields */}
    </form>
  );
};
```

### 4. Context API: Language & Theme

**Purpose**: Provide global configuration (language, theme)  
**Locations**: 
- `src/i18n/language-context.tsx`
- `src/styles/theme/theme-provider.tsx`

### State Management Summary

| Type | Tool | Purpose | Location |
|------|------|---------|----------|
| **Server** | TanStack Query | API data fetching & caching | `state/query-client/` |
| **Client UI** | Zustand | Application state | `state/store/` |
| **Forms** | React Hook Form | Form validation & state | Module-level |
| **Global Config** | Context API | Language, theme | `i18n/`, `styles/theme/` |

---

## Data Fetching & GraphQL

### GraphQL Client

The application uses a **custom GraphQL client** instead of Apollo Client for direct control and simplified setup.

**Location**: `src/lib/graphql-client.ts`

#### GraphQL Client API

```typescript
interface GraphQLClient {
  query<T>(request: GraphQLRequest): Promise<T>;
  mutate<T>(request: GraphQLRequest): Promise<T>;
}

interface GraphQLRequest {
  query: string;              // GraphQL query/mutation string
  variables?: Record<string, any>;  // Query variables
}
```

#### Query Example

```typescript
import { graphqlClient } from 'lib/graphql-client';

// Define GraphQL query
const GET_INVENTORY = `
  query GetInventory($page: Int!) {
    inventories(page: $page) {
      id
      name
      quantity
      price
    }
  }
`;

// Execute query
const data = await graphqlClient.query<InventoryResponse>({
  query: GET_INVENTORY,
  variables: { page: 1 }
});
```

#### Mutation Example

```typescript
const CREATE_INVENTORY = `
  mutation CreateInventory($input: CreateInventoryInput!) {
    createInventory(input: $input) {
      id
      name
      quantity
    }
  }
`;

// Execute mutation
const result = await graphqlClient.mutate<CreateInventoryResponse>({
  query: CREATE_INVENTORY,
  variables: { 
    input: { name: "Item", quantity: 10 }
  }
});
```

### GraphQL Architecture

#### Request Flow

```
Component
  ↓ (useGlobalMutation/useGlobalQuery)
Module Hook (use[Feature]Mutation/Query)
  ↓
GraphQL Query/Mutation Definition
  ↓
graphqlClient.query/mutate()
  ↓
HTTP Client (src/lib/https.ts)
  ↓
SELISE Blocks API Gateway
  ↓
Microservices
```

#### GraphQL File Organization

```
modules/[feature]/graphql/
├── queries.ts        # GraphQL query definitions
├── mutations.ts      # GraphQL mutation definitions
└── fragments.ts      # Reusable query fragments (optional)
```

Example structure:

```typescript
// modules/inventory/graphql/queries.ts
export const GET_INVENTORIES = `
  query GetInventories($page: Int!, $pageSize: Int!) {
    inventories(page: $page, pageSize: $pageSize) {
      edges {
        node {
          id
          name
          quantity
        }
      }
      pageInfo {
        totalCount
        hasNextPage
      }
    }
  }
`;

// modules/inventory/graphql/mutations.ts
export const CREATE_INVENTORY = `
  mutation CreateInventory($input: CreateInventoryInput!) {
    createInventory(input: $input) {
      id
      name
    }
  }
`;
```

### GRAPHQL Schema Naming Conventions

Follow these patterns for API consistency:

| Operation | Pattern | Example |
|-----------|---------|---------|
| **Query** | Plural noun | `TodoTasks`, `Users`, `Invoices` |
| **Mutation** | action + Singular | `createTodoTask`, `deleteTodoTask`, `updateTodoTask` |
| **Filter** | MongoDB syntax | `{ _id: "123" }` (never `itemId`) |
| **Response** | Field name + type | `todo: TodoTask` |

### HTTP Client Configuration

**Location**: `src/lib/https.ts`

The HTTP client handles:
- Authentication token injection
- Error handling
- Request/response interceptors
- Environment-based URL routing

---

## Libraries & Dependencies

### Core Framework

| Library | Version | Purpose |
|---------|---------|---------|
| **React** | 19.0.0 | UI library |
| **React DOM** | 19.0.0 | DOM rendering |
| **TypeScript** | Latest | Type safety |
| **Vite** | Latest | Build tool & dev server |

### Routing & Navigation

| Library | Version | Purpose |
|---------|---------|---------|
| **React Router DOM** | 7.9.4 | Client-side routing |
| **React Router** primitives | Built-in | Route components & hooks |

### State Management

| Library | Version | Purpose |
|---------|---------|---------|
| **TanStack React Query** | 5.73.0 | Server state management |
| **TanStack React Query Devtools** | 5.73.0 | Query debugging |
| **Zustand** | 5.0.2 | Client state management |

### UI Component Framework

| Library | Version | Purpose |
|---------|---------|---------|
| **Radix UI (multiple)** | ~1.x | Unstyled, accessible components |
| **Tailwind CSS** | Latest | Utility-first CSS framework |
| **class-variance-authority** | 0.7.1 | Component variant management |
| **clsx** | 2.1.1 | Conditional className utility |
| **tailwind-merge** | 2.6.0 | Merge conflicting Tailwind classes |
| **lucide-react** | 0.453.0 | Icon library |

### Form Handling

| Library | Version | Purpose |
|---------|---------|---------|
| **React Hook Form** | 7.54.2 | Form state & validation |
| **@hookform/resolvers** | 3.10.0 | Schema validation adapters |
| **Zod** | 3.24.1 | TypeScript schema validation |

### Data & Date Handling

| Library | Version | Purpose |
|---------|---------|---------|
| **date-fns** | 3.6.0 | Date manipulation & formatting |
| **papaparse** | 5.5.2 | CSV parsing |
| **uuid** | 10.0.0 | UUID generation |

### Calendar & Scheduling

| Library | Version | Purpose |
|---------|---------|---------|
| **react-big-calendar** | 1.18.0 | Calendar component |
| **react-day-picker** | 9.11.0 | Date picker |
| **rrule** | 2.8.1 | Recurrence rules |

### Data Visualization

| Library | Version | Purpose |
|---------|---------|---------|
| **recharts** | 2.15.0 | Chart library |
| **TanStack React Table** | 8.20.6 | Headless table (for advanced tables) |

### Advanced UI Components

| Library | Version | Purpose |
|---------|---------|---------|
| **CMDk** | 1.1.1 | Command palette |
| **react-dropzone** | 14.3.8 | File upload handling |
| **react-otp-input** | 3.1.1 | OTP input component |
| **react-phone-number-input** | 3.4.11 | Phone input |
| **emoji-picker-react** | 4.12.2 | Emoji selector |
| **react-easy-crop** | 5.4.2 | Image cropping |

### Rich Text Editing

| Library | Version | Purpose |
|---------|---------|---------|
| **Quill** | 2.0.3 | Rich text editor |

### Drag & Drop

| Library | Version | Purpose |
|---------|---------|---------|
| **@dnd-kit/core** | 6.3.1 | Drag-drop utilities |
| **@dnd-kit/sortable** | 10.0.0 | Sortable lists |
| **react-dnd** | 16.0.1 | Alternative drag-drop |

### File & Media Handling

| Library | Version | Purpose |
|---------|---------|---------|
| **html2canvas** | 1.4.1 | HTML to canvas conversion |
| **jspdf** | 4.0.0 | PDF generation |
| **dompurify** | 3.2.6 | XSS protection for HTML |

### Internationalization (i18n)

| Library | Version | Purpose |
|---------|---------|---------|
| **i18next** | 22.5.1 | Internationalization framework |
| **react-i18next** | 12.3.1 | React i18n integration |

### Security & Authentication

| Library | Version | Purpose |
|---------|---------|---------|
| **@hcaptcha/react-hcaptcha** | 1.11.2 | hCaptcha integration |

### UI Enhancements

| Library | Version | Purpose |
|---------|---------|---------|
| **Sonner** | 2.0.7 | Toast notifications |
| **color** | 5.0.0 | Color manipulation |

### SELISE Blocks Integration

| Library | Version | Purpose |
|---------|---------|---------|
| **@seliseblocks/notifications** | 0.0.5 | SELISE notification service |
| **@seliseblocks/cli** | Latest | Project setup & schema management |

### Development Tools

| Library | Purpose |
|---------|---------|
| **Vitest** | Unit testing framework |
| **@testing-library/react** | React component testing |
| **@testing-library/user-event** | User interaction simulation |
| **@testing-library/jest-dom** | DOM matchers |
| **ESLint** | Code linting |
| **Husky** | Git hooks |
| **CommitLint** | Commit message validation |

---

## Styling & Theming

### CSS Architecture

#### 1. Global Styles
**Location**: `src/styles/globals.css`

Contains:
- Tailwind directives (@tailwind)
- CSS variables
- Global resets
- Base element styles

#### 2. Tailwind CSS Configuration
**Location**: `tailwind.config.js`

Key features:
- Custom color palette (primary, secondary, danger, etc.)
- Design tokens via CSS variables
- Font family: Nunito Sans
- Custom theme extensions

```javascript
theme: {
  extend: {
    colors: {
      primary: {
        50: 'hsl(var(--primary-50))',
        100: 'hsl(var(--primary-100))',
        // ... up to 800
        500: 'hsl(var(--primary-500))',  // Default
      },
      // ... other color scales
    }
  }
}
```

#### 3. PostCSS Configuration
**Location**: `postcss.config.js`

Processes CSS with:
- Tailwind CSS plugin
- Autoprefixer for vendor prefixes

### Theme System

#### 1. Theme Provider
**Location**: `src/styles/theme/theme-provider.tsx`

Features:
- Light/Dark/System theme modes
- localStorage persistence
- System preference detection
- CSS class application

```typescript
type Theme = 'dark' | 'light' | 'system';

interface ThemeContextType {
  theme: Theme;
  setTheme: (theme: Theme) => void;
}

// Usage in components
const { theme, setTheme } = useTheme();
```

#### 2. Theme Colors
Theme colors are applied via CSS variables:

```css
/* CSS Variables */
--primary-50
--primary-100
--primary-500
--primary-800
--background
--foreground
--card
--card-foreground
--primary
--secondary
--danger
--warning
--success
```

#### 3. Using Colors in Components

```typescript
// Tailwind classes
<div className="bg-primary-500 text-white">
  Primary colored box
</div>

// CSS variables
<style>
  .custom {
    background: hsl(var(--primary-500));
  }
</style>
```

### Design Patterns

#### 1. Component Variants (CVA)
Use class-variance-authority for managing component variants:

```typescript
import { cva } from 'class-variance-authority';

const buttonVariants = cva(
  'px-4 py-2 rounded font-semibold',
  {
    variants: {
      variant: {
        primary: 'bg-primary text-white',
        secondary: 'bg-secondary text-black',
        outline: 'border border-primary text-primary',
      },
      size: {
        sm: 'text-sm',
        md: 'text-base',
        lg: 'text-lg',
      },
    },
    defaultVariants: {
      variant: 'primary',
      size: 'md',
    },
  }
);

// Usage
<button className={buttonVariants({ variant: 'outline', size: 'lg' })}>
  Click me
</button>
```

#### 2. Responsive Design
Mobile-first Tailwind approach:

```typescript
<div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3">
  {/* 1 column on mobile, 2 on tablet, 3 on desktop */}
</div>
```

#### 3. Dark Mode
Automatic with theme provider:

```typescript
<div className="bg-white dark:bg-gray-900">
  {/* Light mode: white, Dark mode: gray-900 */}
</div>
```

---

## Internationalization (i18n)

### i18next Configuration

**Location**: `src/i18n/i18n.ts`

```typescript
i18n.use(initReactI18next).init({
  lng: 'en-US',                    // Default language
  fallbackLng: 'en-US',            // Fallback if translation missing
  interpolation: { escapeValue: false },
  returnNull: false,               // Never return null
  resources: {},                   // Loaded dynamically
});
```

### Translation Loading

**Dynamic Loading by Module**:
Each module loads its own translations on demand.

```typescript
// Load translations for a specific language & module
await loadTranslations('en-US', 'inventory');
await loadTranslations('fr-FR', 'inventory');
```

### Language Context

**Location**: `src/i18n/language-context.tsx`

Provides:
- Current language state
- Language switching capability
- Module loading state
- Translation loading functionality

```typescript
const { language, setLanguage, isLoading } = useLanguageContext();

// Switch language
setLanguage('fr-FR');
```

### Using Translations in Components

```typescript
import { useTranslation } from 'react-i18next';

const MyComponent = () => {
  const { t } = useTranslation();
  
  return (
    <div>
      <h1>{t('welcome')}</h1>
      <p>{t('description', { name: 'John' })}</p>
    </div>
  );
};
```

### Translation File Structure

```
API endpoint: /uds/v1/gateway/translations/{language}/{module}

Response format:
{
  "key1": "Translated value 1",
  "key2": "Translated value 2",
  "nested.key": "Nested translation"
}
```

### Language Selector Component

**Location**: `src/components/core/language-selector/`

Provides UI for switching languages. Integrated in the main layout header.

---

## Authentication & Authorization

### Authentication Flow

#### 1. Login Process

```
User enters credentials
  ↓
POST /auth/login → SELISE Blocks API
  ↓
Authentication store updated (Zustand)
  ↓
JWT token stored in memory/localStorage
  ↓
Guard redirects to /dashboard
```

#### 2. Route Protection
```
User accesses protected route
  ↓
<Guard> checks authentication state
  ↓
If logged in: Render component
↓
If not logged in: Redirect to /login
```

#### 3. OIDC (OpenID Connect)
- Single Sign-On support
- Callback route: `/oidc`
- Exchange authorization code for token
- Auto-redirect to dashboard

### Authentication Store

**Location**: `src/state/store/auth/`

```typescript
interface AuthStore {
  user: User | null;
  isAuthenticated: boolean;
  token: string | null;
  setUser: (user: User) => void;
  setToken: (token: string) => void;
  logout: () => void;
}

const { user, isAuthenticated, setUser, logout } = useAuthStore();
```

### Role-Based Access Control (RBAC)

#### 1. Guard Component
Protects entire layout:

```typescript
<Guard>
  <MainLayout /> {/* All routes protected */}
</Guard>
```

#### 2. ProtectedRoute Component
Fine-grained role-based protection:

```typescript
<ProtectedRoute roles={['admin']}>
  <FinancePage />
</ProtectedRoute>

// Can have multiple required roles
<ProtectedRoute roles={['admin', 'manager']}>
  <ReportPage />
</ProtectedRoute>
```

#### 3. Sidebar Menu Filtering
**Location**: `src/hooks/use-filtered-menu.ts`

- Filters menu items based on user roles
- Shows/hides menu items dynamically
- Updates on user change or role update

### Permissions Configuration

**Location**: `src/constant/roles-permissions.ts`

Defines:
- Available roles
- Permissions per role
- Menu item visibility
- Feature access control

### Public Routes

**Location**: `src/constant/auth-public-routes.ts`

Routes accessible without authentication:
- `/login`
- `/signup`
- `/forgot-password`
- etc.

### MFA (Multi-Factor Authentication)

Route: `/verify-mfa`

Supports:
- OTP verification (6-digit codes)
- TOTP (Time-based OTP)
- SMS verification

---

## Module Development Pattern

### Creating a New Module

#### Step 1: Create Module Directory

```bash
mkdir -p src/modules/[module-name]/{pages,component,graphql,hooks,services,types}
```

#### Step 2: Create Module Index (`index.ts`)

```typescript
// src/modules/[module-name]/index.ts
export { [ModuleName]Page } from './pages/[module-name]/[module-name]';
export { [ModuleName]DetailsPage } from './pages/[module-name]-details/[module-name]-details';
```

#### Step 3: Define GraphQL Operations

```typescript
// src/modules/[module-name]/graphql/queries.ts
export const GET_[MODULE_UPPER] = `
  query Get[ModuleName]($page: Int!) {
    [moduleName]s(page: $page) {
      id
      name
      // ... fields
    }
  }
`;

// src/modules/[module-name]/graphql/mutations.ts
export const CREATE_[MODULE_UPPER] = `
  mutation Create[ModuleName]($input: Create[ModuleName]Input!) {
    create[ModuleName](input: $input) {
      id
      name
    }
  }
`;
```

#### Step 4: Create Custom Hooks

```typescript
// src/modules/[module-name]/hooks/use-[module-name]-list.ts
import { useGlobalQuery } from '@/state/query-client';
import { graphqlClient } from '@/lib/graphql-client';
import { GET_[MODULE_UPPER] } from '../graphql/queries';

export const use[ModuleName]List = (page: number) => {
  return useGlobalQuery(
    ['[moduleName]', page],
    () => graphqlClient.query({
      query: GET_[MODULE_UPPER],
      variables: { page }
    })
  );
};
```

#### Step 5: Create Page Components

```typescript
// src/modules/[module-name]/pages/[module-name]/[module-name].tsx
import { use[ModuleName]List } from '../../hooks/use-[module-name]-list';
import { [ModuleName]Table } from '../../component/[module-name]-table/[module-name]-table';
import { LoadingOverlay } from '@/components/core';
import { ErrorAlert } from '@/components/core';

export const [ModuleName]Page = () => {
  const [page, setPage] = useState(1);
  const { data, isLoading, error } = use[ModuleName]List(page);

  if (isLoading) return <LoadingOverlay />;
  if (error) return <ErrorAlert message={error.message} />;

  return (
    <div>
      <h1>[ModuleName] Management</h1>
      <[ModuleName]Table data={data} />
    </div>
  );
};
```

#### Step 6: Register Routes

```typescript
// src/routes/app-routes.tsx
import { [ModuleName]Page } from '@/modules/[module-name]';

// In the <Routes> component:
<Route path="/[module-slug]" element={<[ModuleName]Page />} />
```

#### Step 7: Add Sidebar Menu Item

```typescript
// src/constant/sidebar-menu.ts
{
  title: '[ModuleName]',
  icon: IconComponent,
  href: '/[module-slug]',
  roles: ['admin', 'user'],  // Visible to these roles
}
```

### Module Best Practices

✅ **DO**:
- Keep each module focused on one feature
- Export only page components from `index.ts`
- Use module-specific GraphQL queries
- Create module-specific hooks
- Follow the folder structure exactly
- Use TypeScript strictly (no `any`)
- Implement error boundaries
- Add loading states

❌ **DON'T**:
- Import components from other modules directly
- Create module dependencies
- Share business logic in `lib/` (use hooks instead)
- Use global event emitters
- Create module-specific context providers (use stores instead)

---

## Environment Configuration

### Environment Variables

Vite uses `VITE_` prefix for client-side environment variables.

#### `.env` File Structure

```bash
# API Configuration
VITE_API_BASE_URL=https://api.staging.example.com
VITE_PROJECT_SLUG=my-project
VITE_X_BLOCKS_KEY=your-blocks-key-here

# Feature Flags
VITE_ENABLE_CHAT=true
VITE_ENABLE_ANALYTICS=false

# Third-party Services
VITE_HCAPTCHA_SITE_KEY=your-hcaptcha-key

# Analytics
VITE_GOOGLE_ANALYTICS_ID=G-XXXXXXXXXX
```

#### Environment-Specific Files

```bash
.env              # Default (development)
.env.staging      # Staging environment
.env.production   # Production environment
```

### Accessing Environment Variables

```typescript
// In React/TypeScript code (client-side)
const apiUrl = import.meta.env.VITE_API_BASE_URL;
const projectKey = import.meta.env.VITE_X_BLOCKS_KEY;

// Check if environment variable exists
if (import.meta.env.VITE_ENABLE_CHAT === 'true') {
  // Enable chat feature
}
```

### Build-Time Environment Configuration

```bash
# Set environment before building
BUILD_ENV=dev npm run set-env && npm run build:dev
BUILD_ENV=stg npm run set-env && npm run build:stg
BUILD_ENV=prod npm run set-env && npm run build:prod
```

### Environment Setup Process

1. Copy `.env` template to `.env.{environment}`
2. Fill in environment-specific variables
3. Variables are loaded automatically by Vite
4. Access via `import.meta.env.VITE_*`

---

## Build & Deployment

### Build Process

#### Development Build
```bash
npm run build:dev
# Output: build/ directory (with sourcemaps)
# Used for: Dev/staging environments
```

#### Production Build
```bash
npm run build
# Output: build/ directory (optimized)
# Features:
# - Code minification
# - Tree-shaking
# - CSS optimization
# - Chunk splitting for caching
```

### Build Output

```
build/
├── index.html                    # HTML entry point
├── assets/
│   ├── index-[hash].js          # Main bundle
│   ├── vendor-[hash].js         # React/vendor chunk
│   ├── router-[hash].js         # Router chunk
│   ├── query-[hash].js          # React Query chunk
│   └── style-[hash].css         # CSS bundle
└── manifest.json                # webpack manifest
```

### Deployment Targets

#### 1. Docker Containerization

**Dockerfile** provides multi-stage build:

```dockerfile
# Stage 1: Build
FROM node:20-alpine
WORKDIR /app
COPY . .
RUN npm install && npm run build

# Stage 2: Serve
FROM node:20-alpine
COPY --from=builder /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
CMD ["nginx", "-g", "daemon off;"]
```

#### 2. Azure Static Web Apps

**staticwebapp.config.json** configuration:

```json
{
  "routes": [
    {
      "route": "/*",
      "serve": "/index.html",
      "statusCode": 200
    }
  ],
  "navigationFallback": {
    "rewrite": "/index.html",
    "exclude": ["/images/*", "/api/*"]
  }
}
```

#### 3. Nginx Reverse Proxy

**nginx.conf** for production:

```nginx
server {
  listen 80;
  server_name _;
  
  compress_types text/plain text/css application/javascript;
  
  location / {
    root /usr/share/nginx/html;
    try_files $uri $uri/ /index.html;
  }
  
  location ~ /api/ {
    proxy_pass http://backend-server;
    proxy_set_header Authorization $http_authorization;
  }
}
```

### Performance Optimization

#### 1. Code Splitting
Vite automatically splits code into chunks:

```typescript
// router chunk - loaded when routing
import { Router } from 'react-router-dom';

// async component loading for lazy routes
const Dashboard = lazy(() => import('./pages/dashboard'));
```

#### 2. Image Optimization
- Use WebP format where possible
- Compress images before committing
- Lazy load images with `loading="lazy"`

#### 3. Bundle Analysis
```bash
npm run build
# Check the build output size
# Optimize if > 700KB (configurable in vite.config.ts)
```

### Deployment Checklist

- [ ] Update environment variables for target environment
- [ ] Build without errors: `npm run build`
- [ ] Test locally: `npm run preview`
- [ ] Verify all features work in production build
- [ ] Check performance metrics (Lighthouse)
- [ ] Test authentication flows
- [ ] Verify mobile responsiveness
- [ ] Check console for errors/warnings
- [ ] Deploy using appropriate pipeline
- [ ] Monitor for errors in production

---

## Testing Strategy

### Testing Tools

- **Framework**: Vitest (Vite-native testing)
- **Component Testing**: @testing-library/react
- **User Interaction**: @testing-library/user-event

### Test Structure

```typescript
// Component test example
import { render, screen } from '@testing-library/react';
import { Button } from '@/components/ui-kit/button';

describe('Button Component', () => {
  it('renders with children', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByRole('button', { name: 'Click me' })).toBeInTheDocument();
  });

  it('calls onClick handler', async () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click</Button>);
    
    await userEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalled();
  });
});
```

### Running Tests

```bash
npm test              # Run all tests once
npm test:watch       # Watch mode
npm test:coverage    # Coverage report
npm test:ui          # UI dashboard
```

---

## Development Workflow

### Recommended Git Workflow

```bash
# 1. Create feature branch
git checkout -b feature/my-feature

# 2. Implement changes
npm run dev          # Start dev server

# 3. Lint & test
npm run lint         # Check for issues
npm run lint:fix     # Auto-fix issues
npm test             # Run tests

# 4. Commit with message validation
git add .
git commit -m "feat: add new feature"  # Uses conventional commits

# 5. Push & create PR
git push origin feature/my-feature
```

### Code Quality Standards

- **TypeScript**: Strict mode, no `any` types
- **ESLint**: All checks pass
- **Testing**: Critical business logic covered
- **Accessibility**: WCAG compliance
- **Performance**: No lighthouse issues

---

## Common Patterns & Best Practices

### 1. Error Handling

```typescript
// Use error boundaries at module level
import { ErrorBoundary } from 'react-error-boundary';

<ErrorBoundary FallbackComponent={ErrorFallback}>
  <ModuleComponent />
</ErrorBoundary>
```

### 2. Loading States

```typescript
// Always provide loading UI
if (isLoading) return <LoadingOverlay />;
if (error) return <ErrorAlert message={error.message} />;
return <Content data={data} />;
```

### 3. Form Validation

```typescript
// Always use Zod + React Hook Form
const schema = z.object({
  email: z.string().email(),
  name: z.string().min(2),
});

const form = useForm({ resolver: zodResolver(schema) });
```

### 4. Type Safety

```typescript
// Always type props and state
interface ComponentProps {
  title: string;
  onConfirm: (data: FormData) => Promise<void>;
  isLoading?: boolean;
}

const Component: React.FC<ComponentProps> = ({ title, onConfirm, isLoading = false }) => {
  // ...
};
```

---

## Troubleshooting & FAQ

### Q: How do I add a new microservice integration?

A: Follow these steps:
1. Get the schema from SELISE Cloud (use MCP tools)
2. Create GraphQL queries/mutations in `modules/[feature]/graphql/`
3. Create custom hooks in `modules/[feature]/hooks/`
4. Use hooks in page components

### Q: How do I switch between themes programmatically?

A: Use the theme context:
```typescript
const { setTheme } = useTheme();
setTheme('dark');  // or 'light' or 'system'
```

### Q: How do I add translations for a new language?

A: 
1. Use MCP tools to add language in SELISE Cloud
2. Create translation keys in Cloud Console
3. Load translations dynamically in components
4. Switch language using `useLanguageContext()`

### Q: How do I protect a route based on multiple roles?

A: Use ProtectedRoute with role array:
```typescript
<Route 
  path="/admin" 
  element={
    <ProtectedRoute roles={['admin', 'superadmin']}>
      <AdminPage />
    </ProtectedRoute>
  } 
/>
```

### Q: How do I handle GraphQL errors?

A: The graphqlClient throws on errors:
```typescript
try {
  const data = await graphqlClient.query({ query: MY_QUERY });
} catch (error) {
  console.error('GraphQL Error:', error.message);
  // Handle error UI
}
```

---

## Additional Resources

- **SELISE Blocks Cloud**: https://cloud.seliseblocks.com
- **SELISE Blocks Construct**: https://construct.seliseblocks.com
- **React Documentation**: https://react.dev
- **TanStack Query Docs**: https://tanstack.com/query
- **Tailwind CSS**: https://tailwindcss.com
- **React Router**: https://reactrouter.com
- **Vite Guide**: https://vitejs.dev

---

## Key Takeaways

1. **3-Layer Components**: Feature → Block → UI (always follow hierarchy)
2. **Module Pattern**: Each feature is a self-contained module with standard structure
3. **GraphQL First**: All API communication through custom GraphQL client
4. **State Management**: React Query (server) + Zustand (client) + RHF (forms)
5. **Type Safety**: TypeScript strict mode, Zod validation
6. **Styling**: Tailwind + CSS variables + Theme Provider
7. **i18n**: Dynamic module-based translation loading
8. **RBAC**: Guard + ProtectedRoute for access control
9. **Vite**: Modern build tool with HMR and optimized output
10. **MCP Integration**: Use SELISE Blocks CLI for schema management

---

**Document Version**: 1.0  
**Last Updated**: February 2026  
**Maintained by**: SELISE Digital
