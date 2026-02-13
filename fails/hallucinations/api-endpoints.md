# Hallucinated API Endpoints

## What Happened
GPT-4 confidently generated code using API endpoints that don't exist in the library.

## Context
- Model: GPT-4
- Use case: SDK code generation
- Date: 2024

## Expected vs Actual
**Expected**: Working code using real library methods
**Actual**: Code used made-up function names that seemed plausible

## Root Cause
The model combined patterns from similar libraries to invent believable but non-existent APIs.

## Lesson Learned
Never trust generated code without verifying against official documentation.

## Prevention
1. Always check generated code against official docs
2. Run the code immediately to catch errors
3. Use models with more recent training data
4. Provide API documentation in context when possible
