# poc-nestjs-federated-graphql

> A distributed GraphQL architecture built with NestJS monorepo, orchestrating independent microservices into a unified supergraph using Apollo Federation v2 and custom context propagation.

**Inception (First Commit):** `2025-02-23` • **Batch / Horizon:** `Batch 2024–2025` • **Architecture Domain:** `Federated Microservices / Apollo Gateway`

---

## 📌 Architecture & Overview

`nestjs-microservices-graphql` demonstrates a decoupled, schema-first microservices architecture orchestrated via Apollo Federation v2. Rather than routing client requests through multiple disparate GraphQL endpoints or an ad-hoc REST/gRPC translation layer, the system provides a single entry point—the **API Gateway**—which dynamically composes subgraph schemas from federated backend services (`users` and `posts`) into a cohesive supergraph schema.

* **Context:** Architectural proof-of-concept (PoC) demonstrating federated GraphQL boundaries, cross-service entity resolution, and authentication header propagation across independent NestJS microservices managed within a single monorepo.
* **Key Patterns:**
  * **Apollo Federation v2 Supergraph:** Declarative subgraph isolation allowing individual microservices to own discrete domain models while extending types defined by other services.
  * **Federated Entity Resolution:** Cross-service joins using Apollo directives (`@key`, `@ResolveReference`, `@ResolveField`) allowing the `posts` service to extend the `User` entity with an authored `posts` collection without coupling to the `users` persistence layer.
  * **Context Propagation (Gateway-to-Subgraph):** Apollo Gateway inspects inbound client headers, extracts authentication tokens, and attaches downstream metadata via `RemoteGraphQLDataSource.willSendRequest`, delivering identity context directly to downstream subgraphs.
  * **Monorepo Separation of Concerns:** Managed through NestJS Monorepo tooling (`nest-cli.json`), isolating build targets, dependencies, and independent runtime ports.

### Monorepo Structure

```
nestjs-microservices-graphql/
├── apps/
│   ├── api-gateway/            # Supergraph Gateway (Port 3000)
│   │   ├── src/
│   │   │   ├── auth.context.ts # Gateway context hook validating Authorization header
│   │   │   ├── gateway.module.ts # ApolloGatewayDriver config with IntrospectAndCompose
│   │   │   └── main.ts         # Bootstrap entrypoint for Gateway application
│   │   └── test/               # E2E test suite
│   ├── posts/                  # Posts Subgraph (Port 3001)
│   │   ├── src/
│   │   │   ├── dto/
│   │   │   │   └── create-post.input.ts # InputType for post mutations
│   │   │   ├── entities/
│   │   │   │   ├── post.entity.ts       # Post ObjectType definition
│   │   │   │   └── user.entity.ts       # Stub User entity marked with @key(fields: "id")
│   │   │   ├── current-user.decorator.ts # Custom ParamDecorator extracting 'user' HTTP header
│   │   │   ├── posts.module.ts          # ApolloFederationDriver setup
│   │   │   ├── posts.resolver.ts        # Query/Mutation resolver for Posts
│   │   │   ├── posts.service.ts         # In-memory post store & author filtering
│   │   │   ├── user.resolver.ts         # Resolves User.posts relationship
│   │   │   └── main.ts                  # Subgraph bootstrap
│   │   └── test/
│   └── users/                  # Users Subgraph (Port 3002)
│       ├── src/
│       │   ├── dto/
│       │   │   └── create-user.input.ts # InputType for user creation
│       │   ├── entities/
│       │   │   └── user.entity.ts       # Primary User ObjectType with @key(fields: "id")
│       │   ├── users.module.ts          # ApolloFederationDriver setup
│       │   ├── users.resolver.ts        # Query/Mutation resolver + @ResolveReference
│       │   ├── users.service.ts         # In-memory user store
│       │   └── main.ts                  # Subgraph bootstrap
│       └── test/
├── nest-cli.json               # NestJS multi-app workspace configuration
├── package.json                # Project dependencies, scripts, and Jest config
├── pnpm-lock.yaml              # Lockfile
├── query.gql                   # Reference GraphQL queries and mutations
└── tsconfig.json               # Base TypeScript configuration
```

### Federated Entity Resolution Workflow

1. **Client Query:** The client submits a query requesting all users and their respective posts to the Gateway (`http://localhost:3000/graphql`).
2. **Supergraph Query Planning:** Apollo Gateway parses the query and computes a query plan:
   - Request 1: Query the `users` subgraph on port 3002 to fetch `users { id, email }`.
   - Request 2: Send representation hashes `{ __typename: "User", id: "<userId>" }` to the `posts` subgraph on port 3001.
3. **Subgraph Resolution:**
   - The `posts` service receives the federated representations and triggers `UsersResolver.posts(@Parent() user: User)`.
   - `postsService.forAuthor(user.id)` filters posts associated with the target author ID.
4. **Data Aggregation:** The Gateway merges both responses into a unified JSON payload and returns it to the client.

---

## 🛠 Tech Stack

* **Runtime & Language:** Node.js `>= 22` (specified via `.nvmrc`), TypeScript `^5.7.3`
* **Framework:** NestJS `^11.0.10` (`@nestjs/core`, `@nestjs/common`, `@nestjs/platform-express`)
* **GraphQL & Federation:**
  * `@nestjs/graphql` `^13.0.3`
  * `@nestjs/apollo` `^13.0.3`
  * `@apollo/server` `^4.11.3`
  * `@apollo/gateway` `^2.10.0` (Supergraph composition)
  * `@apollo/subgraph` `^2.10.0` (Federation v2 schema provider)
  * `graphql` `^16.10.0`
* **Package Manager:** `pnpm`
* **Linting & Code Formatting:** ESLint `^9.21.0` (Flat Config `eslint.config.mjs`), Prettier `^3.5.2`
* **Testing:** Jest `^29.7.0`, `ts-jest` `^29.2.6`, Supertest `^7.0.0`

---

## ✨ Features & Endpoints

* **Supergraph Unified Gateway:** Single `/graphql` endpoint unifying multiple domain subgraphs into an Apollo Federation v2 schema.
* **Declarative Cross-Service Entities:**
  * `User` entity owned by `users` service (`@key(fields: "id")`).
  * `User` extended in `posts` service to expose `posts: [Post!]!`.
  * `Post` entity links back to `User` via `@ResolveField() user(@Parent() post: Post)` returning `{ __typename: 'User', id: post.authorId }`.
* **Gateway Context Propagation:** Custom `RemoteGraphQLDataSource` automatically forwarding authenticated user identity downstream via the HTTP `user` header.
* **Custom Parameter Decorator:** `@CurrentUser()` in the `posts` subgraph, parsing downstream context headers injected by the Gateway.

### Key API Routes & Microservice Interfaces

| Service | Port | Protocol | Path / Resolver | Description |
|---|---|---|---|---|
| **API Gateway** | `3000` | HTTP / GraphQL | `/graphql` | Unified Supergraph endpoint and Apollo Playground. Requires `Authorization` header. |
| **Posts Subgraph** | `3001` | HTTP / GraphQL | `/graphql` | Subgraph exposing post operations and `User.posts` federation extension. |
| **Users Subgraph** | `3002` | HTTP / GraphQL | `/graphql` | Subgraph exposing user operations and `User` federated reference resolution. |

### Supergraph Operations (GraphQL)

#### 1. Authentication Header
All queries and mutations submitted to the Gateway must include an `Authorization` header:

```json
{
  "Authorization": "Bearer mock-token-value"
}
```

#### 2. Users Operations

```graphql
# Create a new user
mutation CreateUser {
  createUser(
    createUserInput: {
      id: "123"
      email: "user1@email.com"
      password: "P@ssword123!"
    }
  ) {
    id
    email
    password
  }
}

# Fetch single user by ID
query GetUser {
  user(id: "123") {
    id
    email
  }
}

# Fetch all users
query GetAllUsers {
  users {
    id
    email
  }
}
```

#### 3. Posts Operations

```graphql
# Create a new post linked to an author ID
mutation CreatePost {
  createPost(
    createPostInput: {
      id: "234"
      body: "Sample post content"
      authorId: "123"
    }
  ) {
    id
    body
    authorId
  }
}

# Query single post
query GetPost {
  post(id: "234") {
    id
    body
    authorId
  }
}

# Query all posts
query GetAllPosts {
  posts {
    id
    body
    authorId
  }
}
```

#### 4. Federated Cross-Service Queries

```graphql
# Query users with their nested posts (resolved by posts subgraph)
query GetUsersWithPosts {
  users {
    id
    email
    posts {
      id
      body
      authorId
    }
  }
}

# Query posts with their nested author details (resolved by users subgraph)
query GetPostsWithAuthor {
  posts {
    id
    body
    authorId
    user {
      id
      email
    }
  }
}
```

---

## 🚀 Getting Started

### Prerequisites

* **Node.js**: `>= 22.0.0` (ensure active version matches `.nvmrc`)
* **pnpm**: `>= 9.0.0` (`npm install -g pnpm`)

### Installation

```bash
# Clone the repository
git clone https://github.com/fabogit/poc-nestjs-federated-graphql.git
cd poc-nestjs-federated-graphql

# Install dependencies
pnpm install
```

### Running the Microservices

> [!IMPORTANT]
> **Bootstrapping Order Required**: Because the API Gateway utilizes Apollo `IntrospectAndCompose`, both the `users` and `posts` subgraphs **must be running** before launching `api-gateway`. If the gateway starts before subgraphs are ready, it will fail to compose the supergraph SDL and exit.

Open three independent terminal sessions:

```bash
# Terminal 1: Start Users Subgraph (Port 3002)
pnpm run start:dev users

# Terminal 2: Start Posts Subgraph (Port 3001)
pnpm run start:dev posts

# Terminal 3: Start API Gateway (Port 3000)
pnpm run start:dev api-gateway
```

Once running, access the Apollo Playground / Sandbox at:
`http://localhost:3000/graphql`

Remember to set the HTTP header in the playground:
```json
{
  "Authorization": "Bearer sample-token"
}
```

### Building for Production

```bash
# Compile all workspace apps
pnpm run build

# Run the compiled gateway
pnpm run start:prod
```

### Running Tests and Linting

```bash
# Run unit and integration tests across workspace apps
pnpm run test

# Run tests in watch mode
pnpm run test:watch

# Execute linter across all projects
pnpm run lint

# Format code with Prettier
pnpm run format
```

---

## ⚠️ Technical Debt & Architectural Caveats

The following architectural choices represent proof-of-concept trade-offs that require refactoring before any production adoption:

* `[TECHNICAL DEBT]` **Runtime Schema Composition (`IntrospectAndCompose`)**: The Gateway dynamically discovers subgraphs via HTTP on startup. In production, this causes cascading startup failures if a subgraph is unavailable. Apollo strongly recommends compiling static supergraph schemas using **Apollo Rover CLI** and publishing to **Apollo GraphOS** or static schema registry files.
* `[TECHNICAL DEBT]` **Missing Password Hashing & Sensitive Field Exposure**: The `User` entity and `CreateUserInput` expose `password` directly across the public GraphQL schema. In production, authentication and credential management must never expose plain passwords over GraphQL. Passwords should be hashed using Argon2/bcrypt and omitted from public GraphQL object types.
* `[TECHNICAL DEBT]` **Mock Authentication in Gateway**: `authContext` in `apps/api-gateway/src/auth.context.ts` only checks for the existence of `req.headers.authorization` without validating JWT signatures or claims, returning a static `{ user: { id: 'mock value for user id' } }`.
* `[TECHNICAL DEBT]` **Volatile In-Memory Persistence**: Services (`UsersService`, `PostsService`) store state in private TypeScript in-memory arrays. Restarts wipe all records, and horizontal scaling across multiple instances leads to state inconsistency.
* `[TECHNICAL DEBT]` **Unbatched Cross-Service Queries (N+1 Problem)**: The `posts` field resolver (`user.resolver.ts`) filters posts author-by-author (`postsService.forAuthor(user.id)`). When querying lists of users, this results in the classic N+1 problem. Production federated services require **DataLoader** to batch and cache cross-service key lookups.
* `[TECHNICAL DEBT]` **GraphQL Argument Type Inconsistency**: In `apps/users/src/users.resolver.ts`, `findOne` declares `@Args('id', { type: () => Int }) id: string` while the underlying `User.id` is typed as a GraphQL `ID` (string). This creates schema coercion mismatches.

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
Licensed under [UNLICENSED](package.json).
