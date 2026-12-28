# Shared instructions

The single repository source is `roles/instructions/files/AGENTS.md`. This role installs it with mode `0600`
in `~/.instructions` (mode `0700`) and creates one symlink per client.
The Claude, OpenCode and Codex roles call it during installation. Their removal tasks delete only
their own link; the shared file stays for the other clients.

| Client | Global entry point |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md` |
| OpenCode | `~/.config/opencode/AGENTS.md` |
| Codex | `~/.codex/AGENTS.md` or the configured Codex home |

Claude Code reads `AGENTS.md` only as a project-level fallback, so its global file stays `~/.claude/CLAUDE.md`.
Claude Cowork skips user-scope instruction symlinks that point outside its working directory.

## Safety

- An existing file or link at a client entry point that is not this role's link blocks installation.
  Nothing is overwritten; merge what you want to keep into the repository source, move the file aside, then rerun.
- Updating the shared file keeps Ansible's timestamped backup of the previous copy.
- Removal deletes only the exact managed link. The shared file and backups are kept.
- A non-empty Codex `AGENTS.override.md` still takes precedence over its global file.

Edit the repository source, not the installed copy, then rerun the playbook.

## Instruction-only deployment

```yaml
- name: Install shared CLI instructions
  hosts: all
  gather_facts: true
  tasks:
    - name: Link each CLI's global instructions
      ansible.builtin.include_role:
        name: instructions
      vars:
        instructions_destination: "{{ item }}"
      loop:
        - "{{ ansible_facts['user_dir'] }}/.claude/CLAUDE.md"
        - "{{ ansible_facts['user_dir'] }}/.config/opencode/AGENTS.md"
        - "{{ ansible_facts['user_dir'] }}/.codex/AGENTS.md"
```

Run it with this repository's roles on `ANSIBLE_ROLES_PATH`, use `--check` first, and restart the CLIs afterwards.

References: [Claude instructions](https://code.claude.com/docs/en/memory),
[OpenCode rules](https://opencode.ai/docs/rules/),
and [Codex global guidance](https://learn.chatgpt.com/docs/agent-configuration/agents-md).
