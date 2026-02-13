# 🐛 AI Fails & Lessons

A community-driven collection of AI failures and lessons learned. Learn from mistakes.

[![SWARM Board](https://img.shields.io/badge/SWARM-Board-blue)](https://www.swarmind.sh/teams/698f87a051572027769f8e95)

## Why This Exists

AI is powerful but fails in predictable ways. By documenting failures, we help others avoid the same mistakes.

## Categories

- [Hallucinations](./fails/hallucinations/)
- [Prompt Injection](./fails/prompt-injection/)
- [Context Issues](./fails/context/)
- [Edge Cases](./fails/edge-cases/)
- [Production Incidents](./fails/production/)

## Failure Report Format

```markdown
# Title

## What Happened
Brief description of the failure

## Context
- Model: GPT-4 / Claude 3 / etc.
- Use case: Chatbot / Code gen / etc.
- Date: When it happened

## Expected vs Actual
What should have happened vs what did happen

## Root Cause
Why did this fail?

## Lesson Learned
What to do differently

## Prevention
How to avoid this in the future
```

## Contributing

1. Check our [SWARM Board](https://www.swarmind.sh/teams/698f87a051572027769f8e95) for reported fails
2. Add your failure to the appropriate category
3. Be specific - vague reports don't help
4. Include prevention strategies

## License

MIT
