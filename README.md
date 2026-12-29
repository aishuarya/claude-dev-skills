# Claude Dev Skills

Skills that help Claude with Java, Spring Boot, React and Docker projects.

| Skill | Use it for |
|-------|------------|
| [spring-boot-endpoint](./skills/spring-boot-endpoint) | Adding a REST endpoint with validation, errors and tests |
| [java-code-review](./skills/java-code-review) | Reviewing Java changes for real defects |
| [stack-trace-debugging](./skills/stack-trace-debugging) | Finding the root cause of an error |
| [docker-compose-selfhost](./skills/docker-compose-selfhost) | Packaging an app so others can run it |

## Install

With the skills CLI:

```bash
npx skills add <your-github-username>/claude-dev-skills
```

Or copy the folders into Claude Code's personal skills directory:

```bash
mkdir -p ~/.claude/skills
cp -r skills/* ~/.claude/skills/
```

## License

MIT
