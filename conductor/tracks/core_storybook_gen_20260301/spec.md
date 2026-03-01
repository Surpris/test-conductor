# Specification: Core React component analysis and Storybook story generation

## Overview

This track focuses on the core functionality of the React to Storybook CLI tool. It includes analyzing React functional components using ts-morph to extract props and types, and generating corresponding Storybook story files.

## User Stories

- As a developer, I want to automatically generate a Storybook file for a specific component.
- As a developer, I want to bulk generate stories for all components in a directory.
- As a developer, I want to see the progress of the story generation in the terminal.

## Functional Requirements

- Single file generation from a component file path.
- Bulk generation for all components in a directory.
- Custom output directory for stories.
- Difference-based update of existing Storybook files.
- Basic template generation for Storybook stories.

## Technical Constraints

- React Functional Components support only.
- TypeScript support only.
- Node.js v18+ required.
- Uses ts-morph for AST analysis.
- Uses Commander.js for CLI.
- Uses Node.js MCP SDK for documentation.
