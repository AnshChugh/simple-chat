# Simple Chat

A simple, configurable command-line interface for interacting with a chat model via an API.

## Requirements

To use this script, you will need the following tools installed on your system:

-   `curl`: A command-line tool for transferring data with URLs.
-   `jq`: A lightweight and flexible command-line JSON processor.

## Setup

1.  **Clone the repository** (or simply download the `chat` script).
    ```bash
    # Example for a future remote repository
    # git clone <repository_url>
    # cd simple-chat
    ```

2.  **Make the script executable**:
    ```bash
    chmod +x chat
    ```

## Installation (Adding to PATH)

To use the `chat` command from anywhere on your system, you need to place it in a directory that is included in your system's `PATH` environment variable.

### Option 1: Move the script to a bin directory

A common practice is to have a `~/bin` or `~/.local/bin` directory for user-specific executables and add it to your `PATH`.

1.  Move the script:
    ```bash
    mv chat ~/.local/bin/
    ```

2.  Ensure `~/.local/bin` is in your `PATH`. Add the following line to your shell's configuration file (e.g., `~/.bashrc`, `~/.zshrc`), if it's not already there:
    ```bash
    export PATH="$HOME/.local/bin:$PATH"
    ```
    You will need to restart your shell or source the configuration file (`source ~/.bashrc`) for the changes to take effect.

### Option 2: Add the script's directory to the PATH

Alternatively, you can add the directory where you've stored the `simple-chat` repository to your `PATH`.

1.  Add the following line to your `~/.bashrc` or `~/.zshrc`:
    ```bash
    # Replace /path/to/simple-chat with the actual absolute path
    export PATH="/path/to/simple-chat:$PATH"
    ```
2.  Restart your shell or source the configuration file.

## Usage

The script can be used in three main ways: interactive mode, single-prompt mode, and for configuration.

### Interactive Mode

Run the script without any arguments to start a conversation with the model.

```bash
chat
```

The script will load your saved configuration and start an interactive session. Type `exit` or `quit` to end the conversation.

### Single-Prompt Mode

You can pass a prompt directly as an argument to the script to get a single response.

```bash
chat "What is the capital of France?"
```

### Configuration

The script's configuration is stored in `~/.chat_config`. The script manages this file for you via command-line options.

#### **`--help` or `-h`**

Displays the help message listing all available commands.

```bash
chat --help
```

#### **`--set-url <URL>`**

Sets the base URL for the API endpoint. The script will automatically append `/v1/chat/completions` or `/v1/models` as needed.

```bash
# Example
chat --set-url http://localhost:1234
```

This command will create the `~/.chat_config` file if it doesn't exist.

#### **`--list-models`**

Fetches the list of available models from the configured API endpoint. It then presents a menu for you to choose a new default model.

```bash
chat --list-models
```

This command will also create the configuration file if it's missing.
