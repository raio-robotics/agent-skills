# Raio Agent Skills

Install a skill to give your coding assistant a workflow for using Raio.

| Skill | Workflow |
| --- | --- |
| [`raio-getting-started`](skills/raio-getting-started/SKILL.md) | Install Raio and run the first Python or Rust app. |

From the project where you want to use the skill, run this command and select your assistant.

```bash
npx skills add raio-robotics/agent-skills --skill raio-getting-started
```

Ask your assistant to use `raio-getting-started` to run the Raio Quick Start in Python or Rust.

Each skill lives in its own directory under `skills/` and starts with a `SKILL.md` file. [Agent Skills specification](https://agentskills.io/specification) · [Raio Quick Start](https://raio-robotics.com/docs/quick-start)
