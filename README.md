# Voice Assistant Demo

A simple Python voice assistant script that uses `pyttsx3` for text-to-speech output. The assistant welcomes the user, listens for text input, echoes the response aloud, and exits cleanly when the user types `exit` or `quit`.

## Features

- Uses `pyttsx3` for offline text-to-speech.
- Reads a greeting message aloud on start.
- Echoes user input using both console output and spoken audio.
- Supports `exit` and `quit` commands to end the session.

## Requirements

- Python 3.7 or newer
- `pyttsx3` Python package

## Installation

1. Create a virtual environment (recommended):

   ```sh
   python -m venv .venv
   .venv\Scripts\activate
   ```

2. Install dependencies:

   ```sh
   pip install pyttsx3
   ```

## Usage

Run the script from the project folder:

```sh
python many.py
```

Type any message and press Enter. The assistant will repeat the message back aloud.

To stop the assistant, type:

```sh
exit
```

or

```sh
quit
```

## Notes

- This project is intended as a simple demonstration of Python speech synthesis and console interaction.
- If audio does not work, verify that your system has a working speech driver and that `pyttsx3` was installed correctly.
