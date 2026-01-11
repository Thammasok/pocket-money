# CLAUDE.md

## Project Overview

Build a web application for personal finance tracking (income and expense management) with Domain-Driven Design (DDD) architecture to enable easy domain separation into microservices in the future.

## Repository Status

This repository is currently empty and ready for initial development. Based on the repository name "pocket-money", this appears to be a personal finance or expense tracking application project.

## System Architecture

### Domain-Driven Design Structure

The application is organized into bounded contexts (domains) to facilitate future microservices extraction:

- User Management Domain - User authentication and profile management
- Transaction Domain - Income and expense transactions
- Category Domain - Transaction categorization
- Budget Domain - Budget planning and tracking
- Report Domain - Financial reports and analytics

## Development Setup

## Tech Stack

### Frontend

- Framework: Next.js 16+ (TypeScript)
- Styling: Tailwind CSS
- UI Components: shadcn/ui
- State Management: Zustand
- Form Handling: React Hook Form + Zod
- HTTP Client: Axios

### Backend

- Framework: Express.js (TypeScript)
- Architecture: Layered Architecture (Router → Controller → Service → Repository)
- Validation: Joi
- Authentication: JWT
- Database: Knex js
- API Documentation: Swagger

### Database

- Database: PostgreSQL 18+
- Migration Tool: Liquibase Migrations

## Project Structure

### Backend Architecture

#### Directory Structure (Domain-Driven)

```text
service/
├── src/
│   ├── shared/
│   │   ├── config/
│   │   │   ├── database.ts
│   │   │   ├── env.ts
│   │   │   └── logger.ts
│   │   ├── middleware/
│   │   │   ├── auth.middleware.ts
│   │   │   ├── validation.middleware.ts
│   │   │   ├── error.middleware.ts
│   │   │   └── logger.middleware.ts
│   │   ├── utils/
│   │   │   ├── jwt.util.ts
│   │   │   ├── password.util.ts
│   │   │   ├── response.util.ts
│   │   │   └── date.util.ts
│   │   └── types/
│   │       ├── express.d.ts
│   │       └── common.types.ts
│   │
│   ├── domains/
│   │   ├── user/
│   │   │   ├── domain/
│   │   │   │   ├── user.entity.ts
│   │   │   │   ├── user-profile.entity.ts
│   │   │   │   └── value-objects/
│   │   │   │       ├── email.vo.ts
│   │   │   │       └── password.vo.ts
│   │   │   ├── repository/
│   │   │   │   ├── user.repository.interface.ts
│   │   │   │   ├── user.repository.ts
│   │   │   │   └── user-profile.repository.ts
│   │   │   ├── service/
│   │   │   │   ├── user.service.ts
│   │   │   │   ├── auth.service.ts
│   │   │   │   └── user-profile.service.ts
│   │   │   ├── controller/
│   │   │   │   ├── user.controller.ts
│   │   │   │   └── auth.controller.ts
│   │   │   ├── dto/
│   │   │   │   ├── create-user.dto.ts
│   │   │   │   ├── update-user.dto.ts
│   │   │   │   └── login.dto.ts
│   │   │   ├── validator/
│   │   │   │   └── user.validator.ts
│   │   │   └── routes/
│   │   │       ├── user.routes.ts
│   │   │       └── auth.routes.ts
│   │   │
│   │   ├── transaction/
│   │   │   ├── domain/
│   │   │   │   ├── transaction.entity.ts
│   │   │   │   ├── transaction-attachment.entity.ts
│   │   │   │   └── value-objects/
│   │   │   │       ├── amount.vo.ts
│   │   │   │       └── transaction-type.vo.ts
│   │   │   ├── repository/
│   │   │   │   ├── transaction.repository.interface.ts
│   │   │   │   ├── transaction.repository.ts
│   │   │   │   └── transaction-attachment.repository.ts
│   │   │   ├── service/
│   │   │   │   ├── transaction.service.ts
│   │   │   │   └── transaction-query.service.ts
│   │   │   ├── controller/
│   │   │   │   └── transaction.controller.ts
│   │   │   ├── dto/
│   │   │   │   ├── create-transaction.dto.ts
│   │   │   │   ├── update-transaction.dto.ts
│   │   │   │   └── transaction-filter.dto.ts
│   │   │   ├── validator/
│   │   │   │   └── transaction.validator.ts
│   │   │   └── routes/
│   │   │       └── transaction.routes.ts
│   │   │
│   │   ├── category/
│   │   │   ├── domain/
│   │   │   │   └── category.entity.ts
│   │   │   ├── repository/
│   │   │   │   ├── category.repository.interface.ts
│   │   │   │   └── category.repository.ts
│   │   │   ├── service/
│   │   │   │   └── category.service.ts
│   │   │   ├── controller/
│   │   │   │   └── category.controller.ts
│   │   │   ├── dto/
│   │   │   │   ├── create-category.dto.ts
│   │   │   │   └── update-category.dto.ts
│   │   │   ├── validator/
│   │   │   │   └── category.validator.ts
│   │   │   └── routes/
│   │   │       └── category.routes.ts
│   │   │
│   │   ├── budget/
│   │   │   ├── domain/
│   │   │   │   ├── budget.entity.ts
│   │   │   │   └── budget-alert.entity.ts
│   │   │   ├── repository/
│   │   │   │   ├── budget.repository.interface.ts
│   │   │   │   ├── budget.repository.ts
│   │   │   │   └── budget-alert.repository.ts
│   │   │   ├── service/
│   │   │   │   ├── budget.service.ts
│   │   │   │   └── budget-alert.service.ts
│   │   │   ├── controller/
│   │   │   │   └── budget.controller.ts
│   │   │   ├── dto/
│   │   │   │   ├── create-budget.dto.ts
│   │   │   │   └── update-budget.dto.ts
│   │   │   ├── validator/
│   │   │   │   └── budget.validator.ts
│   │   │   └── routes/
│   │   │       └── budget.routes.ts
│   │   │
│   │   └── report/
│   │       ├── service/
│   │       │   ├── financial-summary.service.ts
│   │       │   ├── expense-analysis.service.ts
│   │       │   └── income-analysis.service.ts
│   │       ├── controller/
│   │       │   └── report.controller.ts
│   │       ├── dto/
│   │       │   └── report-filter.dto.ts
│   │       └── routes/
│   │           └── report.routes.ts
│   │
│   ├── gateways/
│   │   ├── email/
│   │   │   ├── email.gateway.interface.ts
│   │   │   ├── email.gateway.ts
│   │   │   └── templates/
│   │   │       ├── welcome.template.ts
│   │   │       └── budget-alert.template.ts
│   │   ├── storage/
│   │   │   ├── storage.gateway.interface.ts
│   │   │   └── s3.gateway.ts
│   │   └── notification/
│   │       ├── notification.gateway.interface.ts
│   │       └── push-notification.gateway.ts
│   │
│   ├── app.ts
│   └── server.ts
│
├── database/
│   ├── knexfile.ts
│   ├── migrations/
│   │   ├── 20240101000001_create_users_table.ts
│   │   ├── 20240101000002_create_categories_table.ts
│   │   ├── 20240101000003_create_transactions_table.ts
│   │   └── 20240101000004_create_budgets_table.ts
│   └── seeds/
│       ├── 01_users.ts
│       └── 02_categories.ts
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── package.json
├── tsconfig.json
├── .env.example
└── README.md
```

## Best Practices

### Code Quality

1. **TypeScript Strict Mode**: Enable strict type checking
2. **ESLint + Prettier**: Code formatting and linting
3. **Naming Conventions**: Clear, consistent naming
4. **Single Responsibility**: Each class/function has one purpose

### Security

1. **Password Hashing**: Use bcrypt for password hashing
2. **JWT**: Secure token-based authentication
3. **Input Validation**: Validate all inputs with Zod
4. **SQL Injection Prevention**: Use parameterized queries (Knex handles this)
5. **CORS**: Configure proper CORS settings
6. **Rate Limiting**: Implement rate limiting on APIs

### Performance

1. **Database Indexing**: Index frequently queried columns
2. **Query Optimization**: Use Knex query builder efficiently
3. **Caching**: Implement caching where appropriate
4. **Lazy Loading**: Load data only when needed
5. **Pagination**: Implement pagination for large datasets

### Testing

1. **Unit Tests**: Test individual functions/methods
2. **Integration Tests**: Test API endpoints
3. **Component Tests (Backend)**: Test Service components
4. **API Tests**: Test Complete User flow via apis
5. **Component Tests (Frontend)**: Test UI Components
6. **Test Coverage**: Aim for >80% coverage

### Documentation

1. **API Documentation**: Use Swagger
2. **Code Comments**: Comment complex logic
3. **README**: Keep README up to date
4. **Architecture Docs**: Document architectural decisions

---

## Conclusion

This architecture provides:

- ✅ Clean separation of concerns
- ✅ Domain-driven design for future scalability
- ✅ Easy testing and maintenance
- ✅ Type-safe development with TypeScript
- ✅ Ready for microservices migration
- ✅ Modern tech stack with best practices

## Commands

No build scripts or development commands have been configured yet. These will be added as the project develops.
