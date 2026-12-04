# Security

- Manifest requests `asInvoker`; the app never starts elevated and never registers autostart.
- No network access, API keys or AI services are required.
- Rules for later modules: confirm destructive actions, canonicalize/validate file paths, pass process arguments as
  lists (no shell string concatenation), never disable services or security features silently.
- Status: only the shell exists; no file/process/service operations are implemented yet.
