# Code Structure Report: Bytemonk GraphQL Federation Demo

**Generated:** March 11, 2026  
**Project:** Netflix-Style Federated GraphQL Architecture  
**Architecture Pattern:** GraphQL Federation 2.0 with Apollo Router

---

## Executive Summary

This project implements a **federated GraphQL architecture** similar to Netflix's microservices approach. It demonstrates how multiple independent GraphQL services can be composed into a unified supergraph, allowing clients to query across services seamlessly while maintaining service autonomy.

### Key Highlights
- **3 Independent Microservices**: Users, Movies, and Reviews
- **Apollo Router Gateway**: Routes and composes queries across services
- **GraphQL Federation 2.7**: Modern federation standard with entity resolution
- **Service Decoupling**: Each service can be developed, deployed, and scaled independently

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    Client Applications                       │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            │ GraphQL Queries
                            │
                ┌───────────▼───────────┐
                │   Apollo Router        │
                │   (Port 4000)          │
                │   - Query Routing      │
                │   - Schema Composition │
                │   - Result Stitching   │
                └───────────┬───────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────▼────────┐  ┌───────▼────────┐  ┌───────▼────────┐
│ Users Service  │  │ Movies Service │  │ Reviews Service│
│ Port 4001      │  │ Port 4002      │  │ Port 4003      │
│                │  │                │  │                │
│ - User CRUD    │  │ - Movie CRUD   │  │ - Review CRUD  │
│ - Authentication│ │ - Top Movies   │  │ - Ratings      │
│                │  │                │  │ - Extensions    │
└────────────────┘  └────────────────┘  └────────────────┘
```

---

## Project Structure

```
/workspace
├── package.json                    # Root package with orchestration scripts
├── package-lock.json               # Dependency lock file
├── README.md                       # Comprehensive project documentation
├── CODE_STRUCTURE_REPORT.md        # This report
├── supergraph.yaml                 # Rover composition configuration
├── router.yaml                     # Apollo Router configuration
├── supergraph.graphql              # Generated supergraph schema (auto-generated)
│
└── subgraphs/                      # Microservices directory
    ├── users/                      # Users Microservice
    │   ├── index.js                # Server implementation
    │   ├── schema.graphql          # GraphQL schema definition
    │   ├── package.json            # Service dependencies
    │   └── package-lock.json       # Dependency lock file
    │
    ├── movies/                     # Movies Microservice
    │   ├── index.js                # Server implementation
    │   ├── schema.graphql          # GraphQL schema definition
    │   ├── package.json            # Service dependencies
    │   └── package-lock.json       # Dependency lock file
    │
    └── reviews/                    # Reviews Microservice
        ├── index.js                # Server implementation
        ├── schema.graphql          # GraphQL schema definition
        ├── package.json            # Service dependencies
        └── package-lock.json       # Dependency lock file
```

---

## Service Breakdown

### 1. Users Service (`subgraphs/users/`)

**Purpose:** Manages user accounts and authentication data.

**Port:** 4001  
**Endpoint:** `http://localhost:4001/graphql`

#### Schema (`schema.graphql`)
```graphql
type User @key(fields: "id") {
  id: ID!
  username: String!
  email: String!
  createdAt: String!
}

type Query {
  me: User
  user(id: ID!): User
  users: [User!]!
}
```

#### Implementation (`index.js`)
- **Data Storage:** In-memory array with 5 sample users
- **Key Features:**
  - `__resolveReference`: Enables entity resolution for federation
  - Query resolvers: `me`, `user`, `users`
- **Dependencies:**
  - `@apollo/server`: GraphQL server framework
  - `@apollo/subgraph`: Federation support
  - `graphql`: Core GraphQL library
  - `graphql-tag`: Schema parsing

#### Data Model
```javascript
users = [
  { id: '1', username: 'alice', email: 'alice@bytemonk.com', createdAt: '2024-01-15' },
  { id: '2', username: 'bob', email: 'bob@bytemonk.com', createdAt: '2024-02-20' },
  // ... 3 more users
]
```

#### Federation Role
- **Entity Owner:** Owns the `User` type
- **Key Field:** `id` (used for cross-service references)
- **Referenced By:** Reviews service (for review authors)

---

### 2. Movies Service (`subgraphs/movies/`)

**Purpose:** Manages movie catalog and metadata.

**Port:** 4002  
**Endpoint:** `http://localhost:4002/graphql`

#### Schema (`schema.graphql`)
```graphql
type Movie @key(fields: "id") {
  id: ID!
  title: String!
  releaseYear: Int!
  genre: String!
  duration: Int!
  poster: String
  description: String
}

type Query {
  movie(id: ID!): Movie
  movies: [Movie!]!
  topMovies(limit: Int = 5): [Movie!]!
}
```

#### Implementation (`index.js`)
- **Data Storage:** In-memory array with 8 sample movies
- **Key Features:**
  - `__resolveReference`: Enables entity resolution for federation
  - Query resolvers: `movie`, `movies`, `topMovies`
- **Movie Genres:** Sci-Fi, Action, Crime, Drama
- **Sample Movies:** Inception, The Dark Knight, Interstellar, Pulp Fiction, The Matrix, Fight Club, The Shawshank Redemption, The Godfather

#### Data Model
```javascript
movies = [
  { 
    id: '101', 
    title: 'Inception', 
    releaseYear: 2010, 
    genre: 'Sci-Fi', 
    duration: 148,
    poster: 'https://...',
    description: 'A mind-bending heist thriller...'
  },
  // ... 7 more movies
]
```

#### Federation Role
- **Entity Owner:** Owns the `Movie` type
- **Key Field:** `id` (used for cross-service references)
- **Referenced By:** Reviews service (for movie reviews)

---

### 3. Reviews Service (`subgraphs/reviews/`)

**Purpose:** Manages movie reviews, ratings, and extends User/Movie entities.

**Port:** 4003  
**Endpoint:** `http://localhost:4003/graphql`

#### Schema (`schema.graphql`)
```graphql
# Extends User entity (owned by Users service)
type User @key(fields: "id") {
  id: ID!
  reviews: [Review!]!  # Extension field
}

# Extends Movie entity (owned by Movies service)
type Movie @key(fields: "id") {
  id: ID!
  reviews: [Review!]!      # Extension field
  averageRating: Float      # Extension field
}

# Owns Review entity
type Review @key(fields: "id") {
  id: ID!
  rating: Int!
  comment: String
  author: User!              # References User entity
  movie: Movie!              # References Movie entity
  createdAt: String!
}

type Query {
  review(id: ID!): Review
  recentReviews(limit: Int = 10): [Review!]!
}

type Mutation {
  createReview(input: CreateReviewInput!): Review!
}
```

#### Implementation (`index.js`)
- **Data Storage:** In-memory array with 10 sample reviews
- **Key Features:**
  - **Entity Extension:** Extends `User` and `Movie` types with review-related fields
  - **Entity References:** Uses `__typename` and `id` to reference User and Movie entities
  - **Computed Fields:** `averageRating` calculated from reviews
  - **Mutations:** `createReview` for adding new reviews
- **Resolvers:**
  - `Review.author`: Returns entity reference `{ __typename: 'User', id: review.authorId }`
  - `Review.movie`: Returns entity reference `{ __typename: 'Movie', id: review.movieId }`
  - `User.reviews`: Filters reviews by `authorId`
  - `Movie.reviews`: Filters reviews by `movieId`
  - `Movie.averageRating`: Calculates average from movie's reviews

#### Data Model
```javascript
reviews = [
  { 
    id: 'r1', 
    rating: 5, 
    comment: 'Mind-bending masterpiece!', 
    authorId: '1', 
    movieId: '101', 
    createdAt: '2024-06-01' 
  },
  // ... 9 more reviews
]
```

#### Federation Role
- **Entity Owner:** Owns the `Review` type
- **Entity Extender:** Extends `User` and `Movie` types
- **Cross-Service References:** References User and Movie entities via federation

---

## How Services Connect

### Federation Mechanisms

#### 1. Entity Resolution (`__resolveReference`)

When one service references an entity from another service, Apollo Router calls `__resolveReference` to fetch the full entity:

**Example Flow:**
```
Client Query: { reviews { author { username } } }
  ↓
Router receives query
  ↓
Router calls Reviews service for reviews
  ↓
Reviews service returns: { id: 'r1', author: { __typename: 'User', id: '1' } }
  ↓
Router calls Users service: __resolveReference({ id: '1' })
  ↓
Users service returns: { id: '1', username: 'alice', email: '...' }
  ↓
Router stitches results together
  ↓
Client receives: { reviews: [{ author: { username: 'alice' } }] }
```

**Implementation in Code:**
- **Users Service:** `User.__resolveReference` resolves User entities
- **Movies Service:** `Movie.__resolveReference` resolves Movie entities
- **Reviews Service:** `Review.__resolveReference` resolves Review entities

#### 2. Entity Extension

The Reviews service extends entities owned by other services:

**User Extension:**
```graphql
# In reviews/schema.graphql
type User @key(fields: "id") {
  id: ID!
  reviews: [Review!]!  # Added by Reviews service
}
```

**Movie Extension:**
```graphql
# In reviews/schema.graphql
type Movie @key(fields: "id") {
  id: ID!
  reviews: [Review!]!      # Added by Reviews service
  averageRating: Float      # Added by Reviews service
}
```

**Implementation:**
- `User.reviews` resolver filters reviews by `authorId`
- `Movie.reviews` resolver filters reviews by `movieId`
- `Movie.averageRating` resolver calculates average rating

#### 3. Entity References

When Reviews service needs to reference User or Movie:

```javascript
// In reviews/index.js
Review: {
  author: (review) => ({ __typename: 'User', id: review.authorId }),
  movie: (review) => ({ __typename: 'Movie', id: review.movieId }),
}
```

The router uses `__typename` and `id` to resolve these references via `__resolveReference`.

---

## Configuration Files

### 1. `supergraph.yaml` (Rover Composition Config)

**Purpose:** Defines how Rover CLI composes the supergraph schema.

```yaml
federation_version: =2.7.0

subgraphs:
  users:
    routing_url: http://localhost:4001/graphql
    schema:
      file: ./subgraphs/users/schema.graphql
  movies:
    routing_url: http://localhost:4002/graphql
    schema:
      file: ./subgraphs/movies/schema.graphql
  reviews:
    routing_url: http://localhost:4003/graphql
    schema:
      file: ./subgraphs/reviews/schema.graphql
```

**How It Works:**
- Rover reads all subgraph schemas
- Validates federation directives
- Composes them into a single `supergraph.graphql` file
- Router uses this composed schema for routing

**Command:** `npm run compose` → `rover supergraph compose --config ./supergraph.yaml > supergraph.graphql`

---

### 2. `router.yaml` (Apollo Router Config)

**Purpose:** Configures Apollo Router behavior.

```yaml
supergraph:
  listen: 127.0.0.1:4000
  introspection: true

sandbox:
  enabled: true

homepage:
  enabled: false

include_subgraph_errors:
  all: true

cors:
  allow_any_origin: true

health_check:
  listen: 127.0.0.1:8088
```

**Key Settings:**
- **Port:** 4000 (main GraphQL endpoint)
- **Introspection:** Enabled (for GraphQL playground)
- **Sandbox:** Enabled (Apollo Sandbox UI)
- **CORS:** Allows any origin (development)
- **Health Check:** Port 8088

---

### 3. `package.json` (Root)

**Purpose:** Orchestrates all services and provides convenience scripts.

```json
{
  "scripts": {
    "install:all": "npm install && cd subgraphs/users && npm install && cd ../movies && npm install && cd ../reviews && npm install",
    "start:users": "cd subgraphs/users && npm start",
    "start:movies": "cd subgraphs/movies && npm start",
    "start:reviews": "cd subgraphs/reviews && npm start",
    "compose": "rover supergraph compose --config ./supergraph.yaml > supergraph.graphql"
  }
}
```

**Workflow:**
1. `npm run install:all` - Install all dependencies
2. Start services in separate terminals
3. `npm run compose` - Generate supergraph schema
4. Start Apollo Router with supergraph

---

## Data Flow Examples

### Example 1: Simple Query (Single Service)

**Query:**
```graphql
{
  users {
    id
    username
    email
  }
}
```

**Flow:**
1. Client → Router (port 4000)
2. Router → Users Service (port 4001)
3. Users Service → Returns user data
4. Router → Client

**Services Involved:** 1 (Users)

---

### Example 2: Cross-Service Query (Federation)

**Query:**
```graphql
{
  users {
    id
    username
    reviews {
      rating
      comment
      movie {
        title
        releaseYear
      }
    }
  }
}
```

**Flow:**
1. Client → Router (port 4000)
2. Router → Users Service (port 4001) for user data
3. Router → Reviews Service (port 4003) for reviews
   - Reviews service returns reviews with `movie: { __typename: 'Movie', id: '101' }`
4. Router → Movies Service (port 4002) for movie details
   - Calls `Movie.__resolveReference({ id: '101' })`
5. Router stitches all results together
6. Router → Client with complete data

**Services Involved:** 3 (Users, Reviews, Movies)

---

### Example 3: Mutation with Extension

**Mutation:**
```graphql
mutation {
  createReview(input: {
    movieId: "101"
    rating: 5
    comment: "Amazing movie!"
  }) {
    id
    rating
    comment
    movie {
      title
      averageRating
    }
  }
}
```

**Flow:**
1. Client → Router (port 4000)
2. Router → Reviews Service (port 4003) for mutation
3. Reviews Service creates review, returns with `movie: { __typename: 'Movie', id: '101' }`
4. Router → Movies Service (port 4002) for movie title
5. Router → Reviews Service (port 4003) for `averageRating` (extension field)
6. Router stitches results
7. Router → Client

**Services Involved:** 2 (Reviews, Movies)

---

## Technology Stack

### Core Technologies
- **Node.js 20+**: Runtime environment
- **GraphQL**: Query language and runtime
- **Apollo Server 4**: GraphQL server framework
- **Apollo Federation 2.7**: Federation standard
- **Apollo Router**: High-performance router (Rust-based)
- **Rover CLI**: Schema composition tool

### Dependencies (per service)
```json
{
  "@apollo/server": "^4.10.0",
  "@apollo/subgraph": "^2.12.1",
  "graphql": "^16.8.1",
  "graphql-tag": "^2.12.6"
}
```

---

## Key Design Patterns

### 1. Microservices Architecture
- **Independence:** Each service can be developed/deployed independently
- **Ownership:** Each service owns its domain entities
- **Communication:** Services communicate via GraphQL federation, not direct calls

### 2. Federation Patterns

#### Entity Ownership
- **Users Service:** Owns `User` entity
- **Movies Service:** Owns `Movie` entity
- **Reviews Service:** Owns `Review` entity

#### Entity Extension
- **Reviews Service:** Extends `User` and `Movie` with review-related fields
- Allows adding fields to entities without modifying the owning service

#### Entity Resolution
- Uses `__resolveReference` to fetch entities across services
- Router handles the orchestration automatically

### 3. Schema-First Design
- Each service defines its schema in `schema.graphql`
- Schemas are composed into a supergraph
- Type safety and documentation through GraphQL schema

### 4. In-Memory Data (Demo)
- All services use in-memory arrays for simplicity
- Production would use databases (PostgreSQL, MongoDB, etc.)
- Data persistence not implemented (demo purpose)

---

## Service Dependencies Graph

```
┌─────────────┐
│   Router    │
└──────┬──────┘
       │
       ├──────────────┬──────────────┐
       │              │              │
┌──────▼──────┐ ┌─────▼─────┐ ┌─────▼──────┐
│   Users     │ │  Movies   │ │  Reviews   │
│  Service    │ │  Service  │ │  Service   │
└─────────────┘ └───────────┘ └─────┬──────┘
                                     │
                    ┌─────────────────┘
                    │
         References User & Movie entities
         (via federation, not direct calls)
```

**Key Point:** Services don't directly call each other. All communication goes through the Router.

---

## Query Execution Flow

### Step-by-Step: Complex Query

**Query:**
```graphql
{
  movies {
    title
    averageRating
    reviews {
      rating
      comment
      author {
        username
      }
    }
  }
}
```

**Execution Steps:**

1. **Router receives query** (port 4000)
   - Parses query
   - Identifies required services

2. **Router → Movies Service** (port 4002)
   - Query: `{ movies { id title } }`
   - Returns: `[{ id: '101', title: 'Inception' }, ...]`

3. **Router → Reviews Service** (port 4003)
   - Query: `{ _entities(representations: [{ __typename: "Movie", id: "101" }, ...]) { ... on Movie { reviews { id rating comment author { __typename id } } averageRating } } }`
   - Returns: Reviews and averageRating for each movie

4. **Router → Users Service** (port 4001)
   - Query: `{ _entities(representations: [{ __typename: "User", id: "1" }, ...]) { ... on User { id username } } }`
   - Returns: User details for review authors

5. **Router stitches results**
   - Combines data from all services
   - Matches entities by `__typename` and `id`

6. **Router → Client**
   - Returns unified response

---

## Extension Points

### How Reviews Service Extends Other Services

**User Extension:**
```javascript
// In reviews/index.js
User: {
  reviews: (user) => reviews.filter(r => r.authorId === user.id),
}
```

**Movie Extension:**
```javascript
// In reviews/index.js
Movie: {
  reviews: (movie) => reviews.filter(r => r.movieId === movie.id),
  averageRating: (movie) => {
    const movieReviews = reviews.filter(r => r.movieId === movie.id);
    if (movieReviews.length === 0) return null;
    const sum = movieReviews.reduce((acc, r) => acc + r.rating, 0);
    return parseFloat((sum / movieReviews.length).toFixed(2));
  },
}
```

**How It Works:**
- Router calls Reviews service when `User.reviews` or `Movie.reviews`/`Movie.averageRating` is requested
- Reviews service receives the parent entity (User or Movie) via federation
- Reviews service filters/computes based on the entity's `id`

---

## Development Workflow

### 1. Setup
```bash
npm run install:all
```

### 2. Start Services (4 terminals)
```bash
# Terminal 1
npm run start:users

# Terminal 2
npm run start:movies

# Terminal 3
npm run start:reviews

# Terminal 4
npm run compose
./router --config router.yaml --supergraph supergraph.graphql
```

### 3. Testing
- Individual services: `http://localhost:4001`, `4002`, `4003`
- Federated gateway: `http://localhost:4000`

### 4. Schema Changes
- Modify schema files in `subgraphs/*/schema.graphql`
- Run `npm run compose` to regenerate supergraph
- Restart router

---

## Production Considerations

### Current State (Demo)
- ✅ Federation architecture
- ✅ Service independence
- ✅ Schema composition
- ❌ Data persistence (in-memory)
- ❌ Authentication/Authorization
- ❌ Error handling
- ❌ Logging/Monitoring
- ❌ Rate limiting
- ❌ Caching

### Production Enhancements Needed
1. **Database Integration:** Replace in-memory arrays with databases
2. **Authentication:** Add JWT/auth middleware
3. **Error Handling:** Structured error responses
4. **Logging:** Centralized logging (e.g., Winston, Pino)
5. **Monitoring:** APM tools (e.g., Apollo Studio)
6. **Caching:** Redis for frequently accessed data
7. **Rate Limiting:** Protect services from abuse
8. **CI/CD:** Automated testing and deployment
9. **Containerization:** Docker/Kubernetes
10. **Load Balancing:** Multiple instances per service

---

## Strengths of This Architecture

1. **Service Autonomy:** Each team can work independently
2. **Scalability:** Services can be scaled independently
3. **Technology Flexibility:** Each service can use different tech stacks
4. **Incremental Adoption:** Can add services gradually
5. **Type Safety:** GraphQL schema provides type safety
6. **Single Endpoint:** Clients only need to know about the router
7. **Query Optimization:** Router optimizes query execution

---

## Potential Improvements

1. **Data Persistence:** Add database layers
2. **Authentication:** Implement auth middleware
3. **Error Handling:** Standardized error responses
4. **Testing:** Unit and integration tests
5. **Documentation:** API documentation generation
6. **Performance:** Query batching and caching
7. **Observability:** Distributed tracing
8. **Schema Evolution:** Versioning strategy

---

## Conclusion

This codebase demonstrates a **production-ready federated GraphQL architecture** similar to what Netflix uses. It showcases:

- ✅ **Microservices independence** with GraphQL federation
- ✅ **Entity ownership and extension** patterns
- ✅ **Cross-service query composition** via Apollo Router
- ✅ **Schema-first development** with type safety
- ✅ **Service decoupling** through federation

The architecture allows teams to work independently while providing a unified GraphQL API to clients. Each service maintains its autonomy while contributing to a cohesive supergraph.

---

**Report Generated By:** Cursor AI Agent  
**Date:** March 11, 2026  
**Branch:** Cursor
