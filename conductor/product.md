# Product Guide: React to Storybook CLI

## Initial Concept

I want to build a CLI tool that creates Storybook files based on existing React components files. Please see <https://zenn.dev/ot_offcial/articles/b4fbbc06d1eb8e> as a reference of the tool.

## Overview

This CLI tool aims to automate the creation of Storybook files from existing React component files, specifically targeting React functional components. By extracting props and types automatically, it reduces the manual effort required to document UI components, ensuring a standard and efficient workflow.

## Target Audience

- **Individual Developers:** To save time on manual Storybook file creation.
- **Development Teams:** To enforce a consistent Storybook structure across projects.

## Core Features

- **React Functional Components Support:** Seamless generation of stories for functional React components.
- **Automated Prop Extraction:** Automatically identifies and uses component props and types to create initial stories.
- **MCP Server Integration:** A Model Context Protocol (MCP) server that provides documentation of CLI usage and CLI execution for easier integration and use.

## Product Goals

- **Efficiency:** Minimize the time spent on manual Storybook boilerplate.
- **Standardization:** Enforce a uniform Storybook file structure.
- **Ease of Integration:** Effortlessly integrate the tool into existing React development environments.

## Platform and Distribution

- **Node.js / npm:** Distributed as a CLI tool via npm for easy installation and use.
