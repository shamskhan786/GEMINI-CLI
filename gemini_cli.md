# Gemini CLI

The Gemini Command Line Interface (CLI) is an open-source AI agent that allows you to interact with Gemini models directly from your terminal. It's designed to assist with various tasks, including code generation, bug fixing, and document review.

### Installation

Before installing, ensure you have **Node.js version 18 or higher** installed on your system.

You have a few options for installation:

*   **Global Installation (Recommended for regular use)**: This makes the `gemini` command available from any directory.
    ```bash
    npm install -g @google/gemini-cli
    ```
*   **Run Instantly (No permanent installation)**: This downloads and runs the latest version each time you invoke it, suitable for testing or occasional use.
    ```bash
    npx https://github.com/google-gemini/gemini-cli
    ```
*   **Homebrew (macOS/Linux)**:
    ```bash
    brew install gemini-cli
    ```

### Authentication

After installation, you'll need to authenticate to use the Gemini CLI. The most straightforward method is using your existing Google account:

1.  Run `gemini` in your terminal.
2.  When prompted, select "1. Login with Google".
3.  A web browser will open for you to select your Google account and sign in.
4.  Your credentials will be cached locally for future sessions.

Alternatively, you can use a Gemini API key from Google AI Studio by setting it as an environment variable: `export GEMINI_API_KEY="YOUR_API_KEY"`. Other authentication methods for Google Workspace or enterprise users are also available.

### Usage

Once installed and authenticated, you can start using the Gemini CLI by typing `gemini` in your terminal.

The Gemini CLI operates in an interactive Read-Eval-Print Loop (REPL) environment. You can issue commands and prompts to:

*   Generate code.
*   Explain files.
*   Fix bugs.
*   Summarize changes in a codebase.
*   Interact with built-in tools like Google Search grounding, file operations, and shell commands.

For example, you can navigate to a project directory and run `gemini`, then use prompts like:
```
> Write the encoder code for a transformer from scratch.
> Give me a summary of all of the changes made to the codebase today.
```

The CLI also supports slash commands (e.g., `/init` to analyze a project, `/theme` to change the theme).

### Key Features

*   **Free Tier**: Offers 60 requests/minute and 1,000 requests/day with a personal Google account.
*   **Powerful Models**: Access to Gemini 2.5 Pro with a 1M token context window.
*   **Built-in Tools**: Includes tools for web search, file system operations, and running shell commands.
*   **Extensible**: Supports Model Context Protocol (MCP) for custom integrations.
*   **Terminal-first**: Designed for developers who prefer the command line.
