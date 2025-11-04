# 🛒 Advanced E-Commerce Backend (Microservice Architecture)

A production-ready e-commerce backend built with NestJS, featuring a complete microservices architecture with advanced patterns and observability.

## 🏗️ Architecture Overview

This project implements a microservices architecture using NestJS, with the following components:

### Core Services

- **API Gateway** - Single entry point for all client requests
- **Users Service** - User management, authentication, and authorization
- **Products Service** - Product catalog management
- **Orders Service** - Order processing and management
- **Payments Service** - Payment processing and transactions

### Infrastructure Components

- **Message Broker** - RabbitMQ / NATS for asynchronous inter-service communication
- **Database** - PostgreSQL with Prisma ORM
- **Cache** - Redis for caching and session management
- **Observability** - OpenTelemetry for distributed tracing
- **Health Checks** - Comprehensive health monitoring for all services

## 🎯 Key Features

### Architecture Patterns

- ✅ **Microservices Architecture** - Fully decoupled, independently deployable services
- ✅ **API Gateway Pattern** - Centralized routing and request handling
- ✅ **GraphQL Federation** - Optional GraphQL layer for flexible data fetching
- ✅ **Saga Pattern** - Distributed transaction management for order processing
- ✅ **Event-Driven Architecture** - Asynchronous communication via message queues

### Technical Features

- ✅ **Service Discovery** - Dynamic service registration and discovery
- ✅ **Circuit Breaker** - Resilience patterns for fault tolerance
- ✅ **Distributed Tracing** - End-to-end request tracking with OpenTelemetry
- ✅ **Health Checks** - Comprehensive health endpoints for monitoring
- ✅ **Caching Strategy** - Redis-based caching for performance optimization
- ✅ **Database Migrations** - Prisma-based schema management

## 📦 Project Structure

```
advance-ecomerce-nestjs/
├── apps/
│   ├── gateway/              # API Gateway service
│   ├── users/                # Users microservice
│   ├── products/             # Products microservice
│   ├── orders/               # Orders microservice
│   └── payments/             # Payments microservice
├── libs/
│   ├── common/               # Shared utilities
│   ├── database/             # Database configurations
│   ├── messaging/            # Message broker abstractions
│   └── tracing/              # OpenTelemetry setup
├── docker-compose.yml        # Local development environment
├── package.json              # Root package.json
└── README.md                 # This file
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+ and npm/yarn
- Docker and Docker Compose
- PostgreSQL 14+
- Redis 7+
- RabbitMQ or NATS

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd advance-ecomerce-nestjs
```

2. **Install dependencies**
```bash
npm install
# or
yarn install
```

3. **Set up environment variables**
```bash
cp .env.example .env
# Edit .env with your configuration
```

4. **Start infrastructure services**
```bash
docker-compose up -d
```

5. **Run database migrations**
```bash
npm run migrate
```

6. **Start all services**
```bash
# Development mode
npm run start:dev

# Or start services individually
npm run start:dev gateway
npm run start:dev users
npm run start:dev products
npm run start:dev orders
npm run start:dev payments
```

## 🔧 Configuration

### Environment Variables

Each service has its own environment configuration. Key variables include:

```env
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/ecommerce

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# Message Broker
RABBITMQ_URL=amqp://localhost:5672
# or
NATS_URL=nats://localhost:4222

# JWT
JWT_SECRET=your-secret-key
JWT_EXPIRATION=3600

# OpenTelemetry
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
```

## 📡 API Documentation

### Gateway Endpoints

- **REST API**: `http://localhost:3000/api`
- **GraphQL**: `http://localhost:3000/graphql`
- **Health Check**: `http://localhost:3000/health`

### Service Endpoints

- **Users Service**: `http://localhost:3001`
- **Products Service**: `http://localhost:3002`
- **Orders Service**: `http://localhost:3003`
- **Payments Service**: `http://localhost:3004`

## 🔄 Saga Pattern Implementation

The order processing flow uses the Saga pattern to manage distributed transactions:

1. **Order Creation** - Orders service initiates the saga
2. **Inventory Check** - Products service validates stock
3. **Payment Processing** - Payments service handles transaction
4. **Order Confirmation** - Final order status update
5. **Compensation** - Rollback mechanism if any step fails

## 📊 Observability

### Distributed Tracing

OpenTelemetry is configured for distributed tracing across all services:

- Request tracing across service boundaries
- Performance metrics collection
- Error tracking and correlation

### Health Checks

Each service exposes health check endpoints:

```bash
GET /health
GET /health/ready
GET /health/live
```

## 🧪 Testing

```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Test coverage
npm run test:cov
```

## 🏭 Deployment

### Docker

```bash
# Build all services
docker-compose build

# Start all services
docker-compose up -d
```

### Kubernetes

Kubernetes manifests are available in the `k8s/` directory for production deployment.

## 📚 Technology Stack

- **Framework**: NestJS
- **Language**: TypeScript
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Cache**: Redis
- **Message Broker**: RabbitMQ / NATS
- **API**: REST + GraphQL (Federation)
- **Tracing**: OpenTelemetry
- **Containerization**: Docker
- **Orchestration**: Kubernetes (optional)

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License.

## 👥 Authors

- Your Name - *Initial work*

## 🙏 Acknowledgments

- NestJS team for the amazing framework
- Microservices community for best practices
- OpenTelemetry for observability standards

---

**Note**: This is a portfolio project demonstrating advanced microservices architecture patterns. Perfect for technical interviews and showcasing enterprise-level backend development skills! 💎

