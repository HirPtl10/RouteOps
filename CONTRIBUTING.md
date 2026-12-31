# Contributing to RouteOps

Thanks for your interest in improving RouteOps.

## Getting started

1. Fork the repository and clone your fork.
2. Install dependencies with `npm install`.
3. Copy the example environment file and configure the required values.
4. Generate the Prisma client with `npx prisma generate`.
5. Apply the database migrations with `npx prisma migrate dev`.
6. Start the development server with `npm run dev`.

## Making changes

- Create a focused branch for each change.
- Keep pull requests scoped to one feature, fix, or documentation improvement.
- Follow the existing TypeScript, React, and project structure conventions.
- Update documentation when setup steps or user-facing behavior change.
- Avoid committing secrets, local environment files, or generated artifacts.

## Before opening a pull request

- Run the relevant checks and tests available for the area you changed.
- Verify that the application builds when your change affects application code.
- Describe the problem, the approach, and any manual testing performed.
- Link related issues when applicable.

## Pull request review

Please keep the diff focused and provide enough context for reviewers to understand the change. Address review feedback with follow-up commits and explain any feedback you choose not to apply.
