# Build an App with AI

The zip contains two files for AI coding assistants (Claude Code, GitHub Copilot, Cursor, Gemini in Android
Studio, …):

- `AGENTS.md`: rules the assistant reads by itself (use only the zip, where the account and the license go, what not
  to do);
- `AI_PROMPT.md`: a ready-made prompt that creates a basic app with a "Read MRZ" and a "Liveness" button.

## Steps

1. Unzip the package for your platform.
2. Open an empty folder in your assistant.
3. Copy the prompt from `AI_PROMPT.md`, fill in the two lines at the top (path of the unzipped folder, app id) and
   send it.
4. When the assistant tells you where the service account and the license go, put them in those files yourself. Do
   not paste them in the chat.
5. Check the account with `tools/enmobile-doctor.sh` (see [[Doctor Tool|Doctor-Tool]]), then build and run on a real
   device: the camera is required. If something fails, give the error back to the assistant.

Review the code the assistant writes, as you would for a colleague. If the result does not work, compare it with
the [[Android Quick Start|Android-Quick-Start]] or the [[iOS Quick Start|iOS-Quick-Start]].
