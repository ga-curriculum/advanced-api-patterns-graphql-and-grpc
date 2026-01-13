# Advanced API Patterns: GraphQL and gRPC

**Session Time:** 120 minutes

-----

## Table of Contents

1.  Beyond REST: The Need for Efficiency
2.  GraphQL: Flexible Data Querying
3.  gRPC: High-Performance Service Communication
4.  Comparing Architectures: REST vs. GraphQL vs. gRPC
5.  Lab: Implement a GraphQL Layer and gRPC Service
6.  Wrap-Up and Reflection

-----

## Learning Objectives

Upon completion of this session, participants will be able to:

* **Analyze** the limitations of REST regarding over-fetching and under-fetching of data.
* **Design** a GraphQL schema and implement resolvers using Apollo Server.
* **Define** service contracts using Protocol Buffers (`.proto`) for gRPC.
* **Select** the appropriate API pattern (REST, GraphQL, or gRPC) based on system requirements (public API vs. internal microservices).

-----

## Session Breakdown

| Segment | Topic | Duration (minutes) |
| :--- | :--- | :--- |
| **Concept I** | GraphQL Fundamentals & Apollo Server | 45 |
| **Concept II** | gRPC & Protocol Buffers | 30 |
| **Practical Lab** | Lab: Building a GraphQL API | 45 |
| **Total** | | **120 minutes** |

-----

## 1\. Beyond REST: The Need for Efficiency

**Learning Objective:** Analyze the limitations of REST regarding over-fetching and under-fetching.

While REST is the standard for web APIs, it has inefficiencies when dealing with complex data requirements.

### The Problem with REST
1.  **Over-fetching:** Getting more data than you need.
    * *Scenario:* You want a user's *name*.
    * *REST:* `GET /users/1` returns the name, email, address, history, and preferences. You wasted bandwidth downloading the extra info.
2.  **Under-fetching:** Not getting enough data in one request.
    * *Scenario:* You want a user's name *and* their last 3 posts.
    * *REST:* You must call `GET /users/1` first, get the ID, then call `GET /users/1/posts`. That is two network round-trips.



-----

## 2\. GraphQL: Flexible Data Querying

**Learning Objective:** Design a GraphQL schema and implement resolvers.

GraphQL is a query language for APIs. Instead of multiple endpoints (`/users`, `/posts`), you have a **single endpoint**. The client sends a query describing exactly what data it needs, and the server responds with exactly that data.

### Core Concepts

1.  **Schema (The Contract):** Defines types and relationships.
2.  **Query:** The client asking for data.
3.  **Resolver:** The function that fetches the data for a specific field.

### Diagram: The GraphQL Flow

```mermaid
graph LR
    Client[Client App] -- "Query { user { name } }" --> Server[GraphQL Server]
    Server -- "Resolver fetches DB" --> DB[(Database)]
    DB -- Data --> Server
    Server -- "{ 'data': { 'user': { 'name': 'Alice' } } }" --> Client

```

### Example Code (Apollo Server)

**The Schema:**

```graphql
type Book {
  title: String
  author: String
}

type Query {
  books: [Book]
}

```

**The Resolver:**

```javascript
const resolvers = {
  Query: {
    books: () => [
      { title: 'The Awakening', author: 'Kate Chopin' },
      { title: 'City of Glass', author: 'Paul Auster' },
    ],
  },
};

```

---

## 3. gRPC: High-Performance Service Communication

**Learning Objective:** Define service contracts using Protocol Buffers (`.proto`) for gRPC.

While GraphQL is great for Client-to-Server communication, **gRPC (Remote Procedure Call)** is the king of Server-to-Server (Microservices) communication. It was developed by Google.

### Key Differences from REST/JSON

* **Protocol:** Uses HTTP/2 (allows streaming, bi-directional communication).
* **Data Format:** Uses **Protocol Buffers (Protobuf)** instead of JSON. Protobuf converts data into binary (1s and 0s), which is much smaller and faster to transmit than text-based JSON.
* **Structure:** Defined strongly by `.proto` files.

### The `.proto` File

This file acts as the strict contract between services. Both the server and the client use this file to generate code.

```protobuf
syntax = "proto3";

// The Service Definition
service Greeter {
  rpc SayHello (HelloRequest) returns (HelloReply) {}
}

// The Request Structure
message HelloRequest {
  string name = 1;
}

// The Response Structure
message HelloReply {
  string message = 1;
}

```

---

## 4. Comparing Architectures

**Learning Objective:** Select the appropriate API pattern based on system requirements.

| Feature | REST | GraphQL | gRPC |
| --- | --- | --- | --- |
| **Data Format** | JSON (Text) | JSON (Text) | Protobuf (Binary) |
| **Endpoints** | Multiple URLs | Single URL | Single Connection |
| **Flexibility** | Low (Fixed structure) | High (Client decides) | Medium (Strict contract) |
| **Use Case** | Public APIs, simple apps | Mobile apps, complex frontends | Internal microservices, IoT |

---

## 5. Lab: Implement a GraphQL Layer and gRPC Service

**Objective:** Extend an existing API with a GraphQL layer and add a gRPC service definition.

**Scenario:** You are building a "Streaming Service" backend.

1. **Frontend API:** Needs a flexible way to request Movies and Directors (GraphQL).
2. **Backend Internals:** The main API needs to talk to a high-speed "Recommendation Engine" (gRPC).

### Prerequisites

* `npm install @apollo/server graphql`
* `npm install @grpc/grpc-js @grpc/proto-loader`

### Part A: Build the GraphQL Server (Movies)

1. **Create `schema.js`:**
Define a `Movie` type with `title` and `year`. Define a `Query` to get `movies`.
2. **Create `server.js`:**
Initialize `ApolloServer`. Add a hardcoded array of movies in the resolver.
3. **Run and Query:**
Start the server. Open Apollo Sandbox (localhost:4000). Run:
```graphql
query {
  movies {
    title
  }
}

```


*Observation:* Note that you get *only* the title, not the year. This is GraphQL resolving under-fetching/over-fetching.

### Part B: Define the gRPC Service (Recommendations)

1. **Create `recommendation.proto`:**
Define a service `Recommender` with a method `GetRecommendations`. It should accept a `UserId` and return a `MovieList`.
```protobuf
syntax = "proto3";
service Recommender {
  rpc GetBestMovies (UserRequest) returns (MovieResponse);
}
message UserRequest {
  string user_id = 1;
}
message MovieResponse {
  repeated string movie_titles = 1;
}

```


2. **Implementation (Conceptual):**
Review how you would use `@grpc/proto-loader` to load this file in Node.js. In a real microservices architecture, one Node script would be the "Server" implementing this function, and another would be the "Client" calling it.

### Deliverable

1. Screenshot of your Apollo Sandbox successfully returning a list of movies.
2. Your `recommendation.proto` file content.

---

## 6. Wrap-Up and Reflection

**Discussion Questions:**

1. Why might a mobile application developer prefer GraphQL over REST? (Hint: Think about battery life and data usage).
2. Why is gRPC difficult to use directly in a web browser? (Hint: Browsers don't support raw TCP/HTTP2 frames easily).
3. If you change a `.proto` file on the server, what must happen to the client code?

**Resources:**

* [Apollo Server Documentation](https://www.apollographql.com/docs/apollo-server/)
* [gRPC Node.js Tutorial](https://grpc.io/docs/languages/node/basics/)
* [How to GraphQL](https://www.howtographql.com/)
