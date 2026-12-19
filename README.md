# Homework 2 — Ansible Roles + Docker

## Role structure
- **tasks/** — main list of actions the role runs (`main.yml` is the entry point)
- **handlers/** — tasks that run only when notified (e.g. restart nginx after config change)
- **templates/** — Jinja2 files (`.j2`) rendered with variables before copying to the server
- **vars/** — high-priority variables, hard to override (e.g. DB name/user)
- **defaults/** — lowest-priority default variables, easy to override
- **files/** — static files copied to the server as-is
- **meta/** — role metadata: author, description, dependencies on other roles
