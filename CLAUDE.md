# CLAUDE.md - AI Assistant Guide

**Repository**: appointment1
**Last Updated**: 2025-11-18
**Purpose**: Comprehensive guide for AI assistants working on this codebase

---

## 📋 Project Overview

This repository contains an appointment management system. The project is in its initial phase.

### Project Type
- **Domain**: Appointment/Scheduling System
- **Status**: Initial Development Phase

---

## 🏗️ Repository Structure

```
appointment1/
├── CLAUDE.md              # This file - AI assistant guide
├── README.md              # Project documentation (to be created)
├── .gitignore             # Git ignore patterns (to be created)
└── [Source code structure to be determined]
```

### Expected Structure (To Be Implemented)

Based on common appointment system patterns, the structure may evolve to include:

```
src/                       # Source code
├── models/               # Data models (User, Appointment, Schedule, etc.)
├── controllers/          # Business logic controllers
├── services/             # Service layer
├── routes/               # API routes/endpoints
├── middleware/           # Middleware functions
├── utils/                # Utility functions
├── config/               # Configuration files
└── validators/           # Input validation

tests/                     # Test files
├── unit/                 # Unit tests
├── integration/          # Integration tests
└── e2e/                  # End-to-end tests

docs/                      # Additional documentation
├── api/                  # API documentation
├── architecture/         # Architecture diagrams and docs
└── setup/                # Setup guides

scripts/                   # Build, deployment, and utility scripts
```

---

## 🔧 Technology Stack

**To Be Determined** - Update this section once technologies are chosen.

Common stacks for appointment systems:
- **Backend**: Node.js/Express, Python/Django, Ruby/Rails, Java/Spring
- **Frontend**: React, Vue, Angular, Svelte
- **Database**: PostgreSQL, MySQL, MongoDB
- **Authentication**: JWT, OAuth, Session-based
- **Scheduling**: Custom logic or libraries (node-cron, agenda, etc.)

---

## 💻 Development Workflow

### Initial Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd appointment1
   ```

2. **Install dependencies** (once package manager is defined)
   ```bash
   # npm install
   # pip install -r requirements.txt
   # bundle install
   ```

3. **Environment setup**
   - Copy `.env.example` to `.env` (when available)
   - Configure database credentials
   - Set up API keys and secrets

4. **Database setup**
   ```bash
   # Run migrations
   # Seed initial data
   ```

### Daily Development

1. **Pull latest changes**
   ```bash
   git pull origin main
   ```

2. **Create feature branch**
   ```bash
   git checkout -b feature/descriptive-name
   ```

3. **Make changes and test**
   - Write code
   - Add/update tests
   - Run linters and formatters
   - Test locally

4. **Commit and push**
   ```bash
   git add .
   git commit -m "feat: descriptive commit message"
   git push origin feature/descriptive-name
   ```

---

## 📝 Coding Conventions

### General Principles

1. **Code Quality**
   - Write clean, readable, and maintainable code
   - Follow DRY (Don't Repeat Yourself) principle
   - Keep functions small and focused
   - Use meaningful variable and function names

2. **Documentation**
   - Document complex logic with comments
   - Maintain up-to-date README files
   - Document API endpoints
   - Keep CLAUDE.md current

3. **Testing**
   - Write tests for new features
   - Maintain test coverage above 80%
   - Test edge cases and error scenarios
   - Run tests before committing

4. **Security**
   - Never commit sensitive data (passwords, API keys, tokens)
   - Validate all user inputs
   - Implement proper authentication and authorization
   - Follow OWASP security guidelines
   - Sanitize data to prevent SQL injection and XSS

### Naming Conventions

**Files and Folders**:
- Use lowercase with hyphens for files: `user-service.js`, `appointment-controller.js`
- Or use camelCase for modules: `userService.js`, `appointmentController.js`
- Be consistent throughout the project

**Variables and Functions**:
- camelCase for variables and functions: `getUserById`, `appointmentList`
- PascalCase for classes: `AppointmentService`, `UserModel`
- UPPER_CASE for constants: `MAX_APPOINTMENTS`, `API_URL`

**Database**:
- snake_case for table names: `appointments`, `user_schedules`
- Singular or plural (choose one and be consistent)

### Code Style

- Use consistent indentation (2 or 4 spaces)
- Maximum line length: 80-120 characters
- Use semicolons (or don't) - be consistent
- Add trailing commas in multi-line arrays/objects (if applicable)

---

## 🔀 Git Workflow

### Branch Strategy

- `main` - Production-ready code
- `develop` - Development branch (if using Gitflow)
- `feature/*` - New features
- `bugfix/*` - Bug fixes
- `hotfix/*` - Emergency fixes for production
- `claude/*` - AI assistant development branches

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, semicolons, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples**:
```
feat(appointments): add ability to reschedule appointments
fix(auth): resolve token expiration issue
docs(readme): update installation instructions
test(appointments): add unit tests for booking service
```

### Pull Request Guidelines

1. **Title**: Clear and descriptive
2. **Description**:
   - What changes were made
   - Why these changes were necessary
   - How to test the changes
3. **Checklist**:
   - [ ] Code follows project conventions
   - [ ] Tests added/updated
   - [ ] Documentation updated
   - [ ] No merge conflicts
   - [ ] All tests passing

---

## 🤖 AI Assistant Guidelines

### Before Starting Work

1. **Understand the context**
   - Read this CLAUDE.md file thoroughly
   - Review recent commits and PRs
   - Check existing issues and documentation
   - Understand the current branch strategy

2. **Plan the work**
   - Use TodoWrite tool to create task list
   - Break down complex tasks into smaller steps
   - Identify dependencies

3. **Check the environment**
   - Verify current branch
   - Check for uncommitted changes
   - Pull latest changes if needed

### During Development

1. **Code Quality**
   - Follow existing code style and patterns
   - Reuse existing utilities and services
   - Don't introduce security vulnerabilities
   - Validate inputs and handle errors properly

2. **Testing**
   - Write tests for new code
   - Update tests for modified code
   - Run tests before committing
   - Check for breaking changes

3. **Documentation**
   - Update relevant documentation
   - Add code comments for complex logic
   - Update API documentation if endpoints change
   - Keep CLAUDE.md current

### When Completing Work

1. **Review changes**
   - Check git diff for unintended changes
   - Verify all tests pass
   - Ensure no debugging code or console logs remain

2. **Commit properly**
   - Write clear commit messages
   - Follow conventional commit format
   - Group related changes

3. **Push and create PR**
   - Push to the correct branch
   - Create descriptive pull request
   - Link related issues
   - Add testing instructions

### Common Tasks

#### Adding a New Feature

1. Create feature branch: `feature/feature-name`
2. Plan implementation using TodoWrite
3. Write tests first (TDD approach recommended)
4. Implement feature
5. Update documentation
6. Commit and push
7. Create pull request

#### Fixing a Bug

1. Create bugfix branch: `bugfix/issue-description`
2. Write test that reproduces the bug
3. Fix the bug
4. Verify test passes
5. Check for similar bugs
6. Commit and push
7. Create pull request

#### Refactoring Code

1. Create refactor branch: `refactor/area-being-refactored`
2. Ensure all existing tests pass
3. Make refactoring changes
4. Verify all tests still pass
5. Update documentation if needed
6. Commit and push
7. Create pull request

---

## 📚 Key Files and Locations

### Configuration Files

- **Package/Dependency Manager**: TBD (package.json, requirements.txt, etc.)
- **Environment Variables**: `.env` (create from `.env.example`)
- **Linter Config**: TBD (.eslintrc, .pylintrc, etc.)
- **Test Config**: TBD (jest.config.js, pytest.ini, etc.)

### Important Modules

*To be updated as the codebase grows*

---

## 🔍 Common Patterns

### Error Handling

```javascript
// Example pattern - update based on actual stack
try {
  // Operation
} catch (error) {
  logger.error('Operation failed', { error, context });
  throw new CustomError('User-friendly message', { cause: error });
}
```

### API Response Format

```json
{
  "success": true,
  "data": {},
  "message": "Operation successful",
  "timestamp": "2025-11-18T12:00:00Z"
}
```

### Validation

- Validate all inputs at the entry point
- Use validation libraries (Joi, Yup, etc.)
- Return clear error messages
- Sanitize data before storage

---

## 🚀 Deployment

*To be updated when deployment strategy is defined*

### Environments

- **Development**: Local development
- **Staging**: Pre-production testing
- **Production**: Live system

### Deployment Process

1. Merge to main branch
2. Run CI/CD pipeline
3. Deploy to staging
4. Run smoke tests
5. Deploy to production
6. Monitor for issues

---

## 📖 Additional Resources

### Appointment System Concepts

- **Appointments**: Scheduled meetings between users and service providers
- **Availability**: Time slots when service providers are available
- **Booking**: Process of reserving an appointment
- **Cancellation**: Process of canceling a scheduled appointment
- **Rescheduling**: Changing an existing appointment time
- **Notifications**: Reminders and confirmations sent to users
- **Recurring Appointments**: Appointments that repeat on a schedule
- **Wait List**: Queue for unavailable time slots

### Core Features to Consider

1. **User Management**
   - User registration and authentication
   - User profiles (clients and service providers)
   - Role-based access control

2. **Appointment Management**
   - Create, read, update, delete appointments
   - Search and filter appointments
   - Appointment status tracking

3. **Scheduling**
   - Define availability/working hours
   - Manage time slots
   - Handle timezone conversions
   - Prevent double-booking

4. **Notifications**
   - Email confirmations
   - SMS reminders
   - Push notifications
   - Calendar invites

5. **Analytics**
   - Appointment statistics
   - User activity tracking
   - Revenue reporting

---

## ⚠️ Important Notes

### Security Considerations

1. **Authentication**: Implement secure authentication (JWT, OAuth, sessions)
2. **Authorization**: Verify user permissions for all operations
3. **Data Protection**: Encrypt sensitive data at rest and in transit
4. **Input Validation**: Sanitize all user inputs
5. **Rate Limiting**: Prevent abuse of API endpoints
6. **Audit Logging**: Log important security events

### Performance Considerations

1. **Database Indexing**: Index frequently queried fields
2. **Caching**: Cache frequently accessed data
3. **Pagination**: Implement pagination for large datasets
4. **Query Optimization**: Optimize database queries
5. **Async Operations**: Use asynchronous processing for heavy tasks

### Scalability Considerations

1. **Stateless Design**: Keep application stateless for horizontal scaling
2. **Database Scaling**: Plan for database read replicas and sharding
3. **Load Balancing**: Prepare for load balancer integration
4. **Microservices**: Consider service separation for large scale

---

## 🔄 Updating This Document

**When to Update**:
- Technology stack is chosen or changed
- New conventions are established
- Project structure changes significantly
- New development tools are introduced
- Important patterns emerge

**How to Update**:
1. Make changes to CLAUDE.md
2. Update the "Last Updated" date at the top
3. Commit with message: `docs(claude): update AI assistant guide`
4. Ensure all team members (human and AI) are aware

---

## 📞 Getting Help

### For AI Assistants

1. **Read the documentation**: Check README, API docs, and this file
2. **Review the codebase**: Use Task tool with Explore agent
3. **Check git history**: Look at recent commits for context
4. **Ask clarifying questions**: Use AskUserQuestion when uncertain

### For Developers

1. Check project documentation in `docs/`
2. Review this CLAUDE.md for AI assistant conventions
3. Contact project maintainers
4. Create an issue for bugs or feature requests

---

## ✅ Pre-commit Checklist

Before committing code, ensure:

- [ ] Code follows project conventions
- [ ] No sensitive data (passwords, keys, tokens)
- [ ] Tests written and passing
- [ ] Linter passes with no errors
- [ ] Documentation updated if needed
- [ ] No debugging code or console logs
- [ ] Commit message follows conventional format
- [ ] Working on correct branch

---

## 🎯 Current Focus

**Status**: Initial repository setup
**Next Steps**:
1. Define technology stack
2. Set up project structure
3. Configure development environment
4. Create initial documentation
5. Set up CI/CD pipeline

---

*This document is a living guide and should be updated as the project evolves.*
