# Contributing to AI Assistant

## Getting Started

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes
4. Run tests: `pytest tests/ -v`
5. Commit: `git commit -m 'Add amazing feature'`
6. Push: `git push origin feature/amazing-feature`
7. Open a Pull Request

## Code Style

- Follow PEP 8
- Use type hints
- Write docstrings for all functions
- Keep functions small and focused

## Testing

```bash
# Run all tests
pytest tests/ -v

# Run specific test
pytest tests/test_task_service.py -v

# With coverage
pytest tests/ --cov=app --cov-report=html
```

## Commit Messages

Use conventional commits:

```
feat: add new feature
fix: fix bug
docs: update documentation
test: add tests
refactor: refactor code
```

## Pull Request Process

1. Update README.md with any new features
2. Add/update tests for new functionality
3. Ensure all tests pass
4. Request review from maintainers

## Development Setup

```bash
bash scripts/setup.sh
```

## Architecture

- **Models**: SQLAlchemy ORM models
- **Services**: Business logic layer
- **Routes**: API endpoints
- **Schemas**: Pydantic request/response models
