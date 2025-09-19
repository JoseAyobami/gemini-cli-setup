# Gemini CLI Setup Guide for Windows

This guide provides step-by-step instructions to install and configure the Gemini CLI on a Windows system, enabling you to interact with Google's generative AI models directly from your terminal.

---

## 1. Prerequisites

- **Node.js**: You need Node.js and npm (Node Package Manager) to install the CLI.
  - Download and install the latest LTS version from [nodejs.org](https://nodejs.org/).
  - **Important**: During installation, ensure the **"Add to PATH"** option is selected. This makes the `node` and `npm` commands globally available in your terminal.

- **Verify Installation**: Open a new terminal (PowerShell or Command Prompt) and run:
  ```powershell
  node -v
  npm -v
  ```
  You should see the version numbers for both tools.

## 2. Install Gemini CLI Globally

Use `npm` to install the `@google/generative-ai` package globally on your system.

```powershell
npm install -g @google/gemini-cli
```

After installation, verify that the `gemini` command is available:

```powershell
gemini --help

  OR
  
gemini --version
```

You should see a list of available commands and options.

## 3. Get Your API Key

To use the Gemini API, you need a free API key.

1.  Go to **[Google AI Studio](https://aistudio.google.com/)**.
2.  Sign in with your Google account.
3.  Click on **"Get API key"** in the top left menu.
4.  Click **"Create API key"** and copy the generated key to your clipboard.

## 4. Set Your API Key Environment Variable

The CLI needs access to your API key via an environment variable.

### Option 1: Temporary (for the current session)

This key will only be available in the terminal session you set it in.

-   **For Command Prompt (cmd.exe):**
    ```cmd
    set GEMINI_API_KEY=your_api_key_here
    ```
-   **For PowerShell:**
    ```powershell
    $env:GEMINI_API_KEY="your_api_key_here"
    ```

### Option 2: Permanent (Recommended)

This sets the key for all future terminal sessions.

#### Method A: Using the `setx` command

Run this command in either PowerShell or Command Prompt. The variable will be available in any **new** terminal you open afterward.

```powershell
setx GEMINI_API_KEY "your_api_key_here"
```

#### Method B: Using System Settings GUI

1.  Press **Win + S** and search for "Environment Variables".
2.  Click **"Edit the system environment variables"**.
3.  In the "System Properties" window, click the **"Environment Variables..."** button.
4.  Under "User variables", click **"New..."**:
    -   **Variable name**: `GEMINI_API_KEY`
    -   **Variable value**: `your_api_key_here`
5.  Click **OK** on all windows to save. **Restart your terminal** for the changes to take effect.

### Verify the Key is Set

-   **In Command Prompt:** `echo %GEMINI_API_KEY%`
-   **In PowerShell:** `echo $env:GEMINI_API_KEY`

## 5. Run Your First Command

Here are a few examples to test your setup.

**Example 1: Simple text generation**
```powershell
gemini -m gemini-1.5-flash "Write a haiku about backend engineering"
```

**Example 2: Coding help**
```powershell
gemini -m gemini-1.5-pro "Generate a Python FastAPI endpoint for user registration"
```

**Example 3: Interactive chat**
This command starts a REPL-style session where you can have a conversation with Gemini.
```powershell
gemini
```

## 6. Troubleshooting

-   **`'gemini' is not recognized...`**: This usually means Node.js was not installed with PATH enabled, or your terminal needs to be restarted after installation.
-   **`API key not found`**: Double-check that your environment variable is set correctly and that you've restarted your terminal after setting it permanently.
-   **Commands hang or fail**: Confirm you have a stable internet connection and that your API key is valid and active.
