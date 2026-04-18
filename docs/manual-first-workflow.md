# Manual-First Workflow

This is the workflow I want the repo to communicate.

## 1. Map The Input Surface

- identify where input enters the request
- note whether it lives in a query string, body, cookie, or header
- capture a clean baseline request before changing anything

## 2. Establish A Response Signal

Before doing anything fancy, answer one question:

What observable difference tells me the application is reacting to my input?

Examples:

- changed content
- changed status code
- changed response length
- delayed response
- new server error

## 3. Infer The Database Context

Look for clues that change your next step:

- error messages
- comment syntax behavior
- metadata table names
- timing functions
- string concatenation behavior

## 4. Change One Variable At A Time

Good lab notes show control:

- keep the request stable
- mutate one input
- capture what changed
- write down the reasoning before moving forward

## 5. Automate Only After Proving The Signal

The cleanest repos show this order:

1. manual validation
2. repeatable hypothesis
3. controlled automation
4. documentation of output and fix

## 6. Record The Defensive Lesson

Each lab note should end with:

- why the bug existed
- what safer development practice would block it
- what logging or alerting could have helped catch it
