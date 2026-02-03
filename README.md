# GraphQL Gaming API

A GraphQL API built with Apollo Server as a learning project. Features full CRUD operations for games, authors, and reviews with relational data linking.

## Features
- **GraphQL Schema**: Types for Games, Authors, and Reviews
- **Full CRUD Operations**: Create, read, update, and delete games
- **Relational Data**: Nested resolvers connecting games to reviews and authors
- **Apollo Server**: GraphQL server implementation
- **In-Memory Database**: Simulated data storage for development

## Tech Stack
- **GraphQL**: Query language for APIs
- **Apollo Server**: Production-ready GraphQL server
- **Node.js**: JavaScript runtime environment

## API Structure

### Types
- **Game**: Video game entries with title, platform, and associated reviews
- **Author**: Review authors with name and their reviews
- **Review**: Game reviews with rating, content, and author relationships

### Queries
- Get all games, authors, or reviews
- Get single game/author/review by ID

### Mutations
- `addGame`: Create new game entries
- `updateGame`: Modify existing games
- `deleteGame`: Remove games from database

## Getting Started

### Prerequisites
- Node.js installed
- Basic understanding of GraphQL

### Installation
1. Clone the repository
```bash
git clone <your-repo-url>
cd graphql-gaming-api
```

2. Install dependencies
```bash
npm install
```

3. Start the server
```bash
node index.js
```

4. Access the GraphQL playground at `http://localhost:4000`

## Example Queries

### Get all games with their reviews
```graphql
query {
  games {
    id
    title
    platform
    reviews {
      rating
      content
      author {
        name
      }
    }
  }
}
```

### Add a new game
```graphql
mutation {
  addGame(game: {title: "New Game", platform: ["PC"]}) {
    id
    title
    platform
  }
}
```

## Project Structure
```
├── index.js          # Main server file
├── schema.js         # GraphQL type definitions
├── _db.js           # Simulated database
└── README.md        # This file
```

## Learning Objectives
- Understanding GraphQL schemas and type definitions
- Implementing GraphQL resolvers with relationships
- Building CRUD operations with GraphQL mutations
- Setting up Apollo Server with standalone deployment

## License
This is a learning project. Feel free to use and modify for educational purposes.