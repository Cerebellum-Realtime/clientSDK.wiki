# Installation

To install the Cerebellum SDK, you can use the following commands

```bash
npm install @cerebellum/sdk
```

### Local Development Setup

Cerebellum comes with a Docker image for local development, allowing you to test your application easily.

If you have Docker installed, run the following command to start the local development server:

```
npx cerebellum-start
```

This command will start the Cerebellum local development environment with the following components:

- The main Cerebellum WebSocket server on port `8001` for real-time communication.
- Example authentication route on port `3000`.
- Local DynamoDB server on port `8000`.
- Redis server on port `6379`.

Both the DynamoDB and Redis servers are required for the Cerebellum server to function properly.

To stop the local development server, run the following command:

```
npx cerebellum-stop
```

### Server Repository

The Cerebellum server takes care of all the backend functionalities, for you so you do not need to modify it unless you want to extend its capabilities. If you are interested in extending or understanding the backend, you can visit our [[server repository](https://github.com/your-repo/cerebellum-server)](https://github.com/your-repo/cerebellum-server) to see the source code of the Cerebellum server.