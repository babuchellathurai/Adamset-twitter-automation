# CLAUDE.md - AI Assistant Guide for Adamset Twitter Automation

This document provides AI assistants with essential context about the Adamset Twitter Automation project, including codebase structure, development workflows, and key conventions.

---

## Project Overview

**Repository**: `babuchellathurai/Adamset-twitter-automation`
**Purpose**: Twitter automation platform for managing social media presence, scheduling posts, and automating engagement.
**Current Status**: Initial development phase

### Key Objectives
- Automate Twitter posting and scheduling
- Manage multiple Twitter accounts efficiently
- Provide analytics and engagement tracking
- Handle media uploads and thread management
- Implement safe rate-limiting and error handling

---

## Repository Structure

### Current Structure
```
Adamset-twitter-automation/
├── .git/                 # Git repository
├── README.md            # Project documentation
└── CLAUDE.md           # This file
```

### Planned/Expected Structure
```
Adamset-twitter-automation/
├── src/                 # Source code
│   ├── api/            # Twitter API integration
│   ├── auth/           # Authentication handling
│   ├── scheduler/      # Post scheduling logic
│   ├── analytics/      # Analytics and metrics
│   ├── utils/          # Utility functions
│   └── config/         # Configuration management
├── tests/              # Test files
│   ├── unit/          # Unit tests
│   ├── integration/   # Integration tests
│   └── fixtures/      # Test data and mocks
├── docs/               # Documentation
├── scripts/            # Utility scripts
├── .env.example        # Environment variables template
├── .gitignore         # Git ignore rules
├── package.json       # Node.js dependencies (if using Node)
├── requirements.txt   # Python dependencies (if using Python)
└── README.md          # Project documentation
```

---

## Technology Stack

### To Be Determined
When implementing, consider:
- **Language**: Python (recommended for Twitter API libraries) or Node.js
- **Twitter API**: Twitter API v2 or compatible libraries
- **Database**: SQLite (simple), PostgreSQL (production), or MongoDB
- **Task Queue**: Celery (Python) or Bull (Node.js) for scheduling
- **Testing**: pytest (Python) or Jest (Node.js)

---

## Development Workflow

### Git Branching Strategy

**Main Branch**: `main` (or default branch)
**Feature Branches**: Use Claude-specific branches following the pattern:
- Format: `claude/claude-md-<session-id>`
- Example: `claude/claude-md-mic1zo3g9sls4r6g-01J7mUWVZZeCj1QPyZBZiVoS`

### Commit Guidelines

1. **Commit Messages**: Use clear, descriptive messages
   - Format: `<type>: <description>`
   - Types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`
   - Example: `feat: add tweet scheduling functionality`

2. **Commit Frequency**: Commit logical units of work
   - After completing a feature or fix
   - Before major refactoring
   - When tests are passing

3. **Push Strategy**:
   ```bash
   git push -u origin claude/claude-md-<session-id>
   ```
   - Retry up to 4 times with exponential backoff on network errors

### Pull Request Process

1. Ensure all tests pass
2. Update documentation as needed
3. Include summary of changes
4. Reference any related issues
5. Use PR template if available

---

## Code Conventions

### General Principles

1. **Simplicity Over Complexity**
   - Write straightforward code
   - Avoid premature optimization
   - Don't add features not explicitly requested

2. **Security First**
   - Never commit API keys, tokens, or credentials
   - Use environment variables for sensitive data
   - Validate all user inputs
   - Implement rate limiting to respect Twitter API limits

3. **Error Handling**
   - Handle API rate limits gracefully
   - Provide clear error messages
   - Log errors for debugging
   - Implement retry logic for transient failures

### Code Style

#### Python (if applicable)
```python
# Use type hints
def schedule_tweet(content: str, scheduled_time: datetime) -> TweetSchedule:
    """Schedule a tweet for future posting.

    Args:
        content: Tweet text content
        scheduled_time: When to post the tweet

    Returns:
        TweetSchedule object with scheduling details
    """
    pass

# Use descriptive variable names
tweet_content = "Hello, world!"
posting_time = datetime.now() + timedelta(hours=1)
```

#### JavaScript/TypeScript (if applicable)
```javascript
// Use async/await for asynchronous operations
async function scheduleTweet(content, scheduledTime) {
  try {
    const result = await twitterClient.createTweet({
      text: content,
      scheduledAt: scheduledTime
    });
    return result;
  } catch (error) {
    logger.error('Failed to schedule tweet:', error);
    throw error;
  }
}
```

### File Organization

1. **Single Responsibility**: Each module should have one clear purpose
2. **Logical Grouping**: Group related functionality together
3. **Clear Naming**: Use descriptive file and function names
4. **Separation of Concerns**: Keep API logic, business logic, and data access separate

---

## Security Considerations

### Critical Rules

1. **Never Commit Secrets**
   - API keys, access tokens, consumer secrets
   - User credentials
   - Database passwords
   - Use `.env` files (listed in `.gitignore`)

2. **Environment Variables**
   ```bash
   # .env.example structure
   TWITTER_API_KEY=your_api_key_here
   TWITTER_API_SECRET=your_api_secret_here
   TWITTER_ACCESS_TOKEN=your_access_token_here
   TWITTER_ACCESS_SECRET=your_access_secret_here
   DATABASE_URL=your_database_url_here
   ```

3. **Input Validation**
   - Sanitize all user inputs
   - Validate tweet content (length, characters)
   - Check file types for media uploads
   - Prevent SQL injection if using databases

4. **Rate Limiting**
   - Respect Twitter API rate limits
   - Implement exponential backoff
   - Track API usage per endpoint
   - Queue requests during high-traffic periods

### Twitter API Rate Limits (as of 2025)

- **Tweet Creation**: 200 tweets per 15 minutes
- **Read Operations**: Varies by endpoint (typically 15-900 requests per 15 minutes)
- **Account Management**: Limited operations

Always check current limits at: https://developer.twitter.com/en/docs/twitter-api/rate-limits

---

## Testing Strategy

### Test Coverage Goals

- Unit tests for core business logic
- Integration tests for API interactions
- Mock Twitter API responses in tests
- Test error handling and edge cases

### Running Tests

```bash
# Python example
pytest tests/ -v --cov=src

# Node.js example
npm test
npm run test:coverage
```

### Test Organization

```
tests/
├── unit/
│   ├── test_scheduler.py
│   ├── test_auth.py
│   └── test_utils.py
├── integration/
│   ├── test_twitter_api.py
│   └── test_database.py
└── fixtures/
    ├── mock_tweets.json
    └── mock_responses.json
```

---

## Common Tasks & Patterns

### Adding a New Feature

1. **Plan the implementation** using TodoWrite tool
2. **Read existing code** to understand patterns
3. **Implement incrementally** with tests
4. **Commit logical units** of work
5. **Update documentation** as needed

### Working with Twitter API

```python
# Example pattern for Twitter API calls
import tweepy
import time
from functools import wraps

def handle_rate_limit(max_retries=3):
    """Decorator to handle rate limiting."""
    def decorator(func):
        @wraps(func)
        def wrapper(*args, **kwargs):
            for attempt in range(max_retries):
                try:
                    return func(*args, **kwargs)
                except tweepy.TooManyRequests as e:
                    wait_time = 2 ** attempt * 60  # Exponential backoff
                    logger.warning(f"Rate limited. Waiting {wait_time}s")
                    time.sleep(wait_time)
            raise Exception("Max retries exceeded")
        return wrapper
    return decorator

@handle_rate_limit()
def post_tweet(content):
    """Post a tweet with rate limit handling."""
    return client.create_tweet(text=content)
```

### Database Operations

- Use connection pooling for efficiency
- Always close connections/sessions
- Use transactions for multi-step operations
- Index frequently queried fields

### Logging

```python
import logging

# Configure logging
logging.basicConfig(
    level=logging.INFO,
    format='%(asctime)s - %(name)s - %(levelname)s - %(message)s'
)
logger = logging.getLogger(__name__)

# Usage
logger.info("Tweet scheduled successfully")
logger.error("Failed to authenticate with Twitter API", exc_info=True)
```

---

## Development Guidelines for AI Assistants

### Before Making Changes

1. **Read relevant files** first - never propose changes to unread code
2. **Understand the context** - check related modules and dependencies
3. **Use TodoWrite** for multi-step tasks to track progress
4. **Check for existing patterns** - maintain consistency

### During Implementation

1. **Follow established patterns** in the codebase
2. **Write tests** for new functionality
3. **Handle errors gracefully** - especially for API calls
4. **Update documentation** when adding features
5. **Commit frequently** with clear messages

### Code Review Checklist

- [ ] No hardcoded credentials or API keys
- [ ] Proper error handling implemented
- [ ] Rate limiting considered for API calls
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] Code follows project conventions
- [ ] No unnecessary complexity added
- [ ] Security best practices followed

### When to Ask for Clarification

- Multiple valid implementation approaches exist
- Architectural decisions needed (database choice, framework, etc.)
- Unclear requirements or acceptance criteria
- Security implications of a feature
- Breaking changes to existing functionality

---

## Common Pitfalls to Avoid

1. **Over-engineering**: Don't add features or abstractions not explicitly needed
2. **Ignoring Rate Limits**: Always respect Twitter API limits
3. **Poor Error Handling**: Don't let API errors crash the application
4. **Credential Exposure**: Never commit secrets or sensitive data
5. **Inadequate Testing**: Don't skip tests for critical functionality
6. **Inconsistent Patterns**: Follow existing code styles and patterns
7. **Missing Documentation**: Update docs when changing functionality

---

## Resources

### Twitter API Documentation
- [Twitter API v2 Docs](https://developer.twitter.com/en/docs/twitter-api)
- [Rate Limits](https://developer.twitter.com/en/docs/twitter-api/rate-limits)
- [Authentication](https://developer.twitter.com/en/docs/authentication/oauth-2-0)

### Useful Libraries
- **Python**: `tweepy`, `python-twitter`, `schedule`, `celery`
- **Node.js**: `twitter-api-v2`, `node-schedule`, `bull`

### Development Tools
- **Testing**: pytest, Jest, Mocha
- **Linting**: pylint, ESLint, Black
- **Type Checking**: mypy (Python), TypeScript

---

## Project Status

**Last Updated**: 2025-11-23
**Current Phase**: Initial Development
**Active Branch**: `claude/claude-md-mic1zo3g9sls4r6g-01J7mUWVZZeCj1QPyZBZiVoS`

---

## Quick Reference

### Essential Commands

```bash
# Git operations
git status
git add .
git commit -m "feat: description"
git push -u origin claude/claude-md-<session-id>

# Testing (example for Python)
pytest tests/ -v

# Linting (example for Python)
pylint src/
black src/

# Environment setup
cp .env.example .env
# Edit .env with actual credentials
```

### File Reading Priority

When exploring the codebase:
1. README.md - project overview
2. This CLAUDE.md - development guide
3. Configuration files (package.json, requirements.txt, etc.)
4. Source code in logical order (entry point → core modules → utilities)

---

## Notes for Future Development

As the project grows:
- Keep this document updated with actual structure and patterns
- Document any architectural decisions
- Add examples of common patterns used in the codebase
- Update technology stack section with chosen tools
- Add troubleshooting section for common issues
- Include performance optimization guidelines

---

*This document should be treated as a living guide. Update it as the project evolves and new patterns emerge.*
