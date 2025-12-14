# Project-Specific Convex Skill Template

Use this template to create a project-specific Convex skill for your project.

## Setup Instructions

### Step 1: Copy to Your Project

```bash
# Copy the template to your project's .claude/skills/ directory
cp -r templates/project-convex-skill/ /path/to/your-project/.claude/skills/your-project-convex/
```

Or on Windows:
```powershell
Copy-Item -Recurse "templates\project-convex-skill\*" "C:\path\to\your-project\.claude\skills\your-project-convex\"
```

### Step 2: Replace Placeholders

Open each file and replace the placeholders:

| Placeholder | Replace With | Example |
|-------------|--------------|---------|
| `{{PROJECT_NAME}}` | Your project name | `myapp` |
| `{{TABLE_1}}` | Your main user-owned table | `posts` |
| `{{TABLE_1_REASON}}` | Why it's dangerous | `User-owned, grows constantly` |
| `{{TABLE_2}}` | Another large table | `comments` |
| `{{TABLE_2_REASON}}` | Why it's dangerous | `Large documents (~5KB each)` |
| `{{TABLE_3}}` | Another table | `notifications` |
| `{{TABLE_3_REASON}}` | Why it's dangerous | `Grows quickly per user` |
| `{{FIELD_1}}` | Recent schema field | `status` |
| `{{FIELD_1_DESC}}` | Field description | `pending/active/completed` |
| `{{FIELD_2}}` | Another schema field | `metadata` |
| `{{FIELD_2_DESC}}` | Field description | `JSON object with extra info` |
| `{{PATTERN_1_NAME}}` | Custom pattern name | `Real-time Updates` |
| `{{PATTERN_1_DESCRIPTION}}` | Pattern description | `How we handle live updates` |
| `{{PATTERN_2_NAME}}` | Another pattern | `Background Jobs` |
| `{{PATTERN_2_DESCRIPTION}}` | Pattern description | `Async processing pattern` |
| `{{MAIN_FILE}}` | Main queries file | `posts` |

### Step 3: Customize Content

1. **Add your actual tables** to the tables list
2. **Document your indexes** in the Indexes section
3. **Add project-specific patterns** your team uses
4. **List recent schema fields** that were added

### Step 4: Test the Skill

1. Open your project in Claude Code
2. Work on a file in `convex/` directory
3. The skill should trigger automatically
4. Check that the patterns are helpful

## Example: Completed Template

See the `examples/zwoofi-convex/` directory for a real-world example of a completed project-specific skill.

## Tips

- **Keep it focused**: Only include patterns specific to YOUR project
- **Update regularly**: When you add new tables or fields, update the skill
- **Document gotchas**: If you hit a production error, add it to the skill
- **Link to code**: Reference actual file paths in your project
