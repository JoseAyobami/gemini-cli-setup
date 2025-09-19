# Gemini CLI Setup Guide for Linux (Ubuntu)

This guide provides step-by-step instructions to install and configure the Gemini CLI on an Ubuntu system, enabling you to interact with Google's generative AI models directly from your terminal.

---

## 1. Prerequisites

- **Node.js**: You need Node.js and npm (Node Package Manager) to install the CLI. We recommend using NodeSource to install a modern version.

  ```bash
  # Download and execute the NodeSource setup script for Node.js 20.x
  curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -

  # Install Node.js and npm
  sudo apt-get install -y nodejs
  ```

- **Verify Installation**: Open a new terminal and run:
  ```bash
  node -v
  npm -v
  ```
  You should see the version numbers for both tools.

## 2. Install Gemini CLI Globally

Use `npm` to install the `@google/generative-ai` package globally on your system. The `-g` flag ensures the command is available system-wide.

```bash
sudo npm install -g @google/gemini-cli
```

After installation, verify that the `gemini` command is available:

```bash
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

```bash
export GEMINI_API_KEY="your_api_key_here"
```

### Option 2: Permanent (Recommended)

This sets the key for all future terminal sessions by adding it to your shell's startup file.

1.  Open your shell configuration file. This is typically `~/.bashrc` for Bash (the default shell) or `~/.zshrc` for Zsh.
    ```bash
    # For Bash
    nano ~/.bashrc

    # For Zsh
    nano ~/.zshrc
    ```

2.  Add the following line to the end of the file:
    ```bash
    export GEMINI_API_KEY="your_api_key_here"
    ```

3.  Save the file (`Ctrl+O`, `Enter`) and exit nano (`Ctrl+X`).

4.  Apply the changes to your current session by "sourcing" the file:
    ```bash
    # For Bash
    source ~/.bashrc

    # For Zsh
    source ~/.zshrc
    ```

### Verify the Key is Set

Run the following command. It should print your API key.
```bash
echo $GEMINI_API_KEY
```

## 5. Run Your First Command

Here are a few examples to test your setup.

**Example 1: Simple text generation**
```bash
gemini -m gemini-1.5-flash "Write a haiku about open-source software"
```

**Example 2: Coding help**
```bash
gemini -m gemini-1.5-pro "Generate a bash script to find all files larger than 100MB"
```

**Example 3: Interactive chat**
This command starts a REPL-style session where you can have a conversation with Gemini.
```bash
gemini
```

## 6. Troubleshooting

-   **`gemini: command not found`**: This usually means the npm global bin directory is not in your `PATH`. Restarting your terminal often fixes this. If not, ensure that `~/.npm-global/bin` (or similar) is in your `PATH`.
-   **`API key not found`**: Double-check that your environment variable is set correctly in your `.bashrc` or `.zshrc` and that you've reloaded your shell with `source` or by opening a new terminal.
-   **Commands hang or fail**: Confirm you have a stable internet connection and that your API key is valid and active.
