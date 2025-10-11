# 🚀 Claude Code Quick Reference Guide
## For Course Instructors & Students

---

## ⚡ Getting Started (2 Minutes)

### **Installation:**
```bash
npm install -g @anthropic-ai/claude-code
```

### **Start Claude Code:**
```bash
cd your-project
claude
```

### **You'll see:**
```
Claude Code CLI v1.x.x
Project: /path/to/your-project
Model: claude-3-5-sonnet-20241022

Ready to help! What would you like to work on?

claude>
```

### **Exit Claude Code:**
- Type `exit` or press `Ctrl+C` (twice)

---

## 💬 Conversation Patterns That Work

### **Pattern 1: The Specific Request**
```
❌ Bad: "Create an API"

✅ Good: "Create a REST API using Express and PostgreSQL with these endpoints:
- POST /api/users - create user
- GET /api/users/:id - get user by ID
- PUT /api/users/:id - update user

Use async/await and proper error handling."
```

### **Pattern 2: The Context-First**
```
✅ "I'm building a todo app with React and Node.js. I already have
    the backend API running at http://localhost:3000. Now I need to create
    a React component that fetches and displays the todos.

    Can you create a TodoList component using hooks that:
    - Fetches from /api/todos on mount
    - Shows loading state
    - Handles errors"
```

### **Pattern 3: The Iterative Refinement**
```
You> Create a login form component

Claude> [Creates basic form]

You> Add email validation and show error messages

Claude> [Adds validation]

You> Style it to match our design system - use Button and Input from components/ui

Claude> [Updates with design system]
```

### **Pattern 4: The "Show First" Pattern**
```
You> Before we refactor the auth system, can you read through
     middleware/auth.js and explain how it currently works?

Claude> [Reads and explains]

You> Now let's refactor it to use refresh tokens...

Claude> [Makes informed changes]
```

### **Pattern 5: The Learning Conversation**
```
You> I need to implement pagination. Can you add it and explain
     how it works so I understand?

Claude> [Implements and teaches]
```

---

## 🔧 What Claude Code Can Do

### **File Operations:**
- ✅ Read any file in your project
- ✅ Create new files
- ✅ Edit existing files
- ✅ Delete files (with confirmation)
- ✅ See your project structure

### **Command Execution:**
- ✅ Run npm/yarn commands
- ✅ Execute git operations
- ✅ Run tests
- ✅ Start servers
- ✅ Run build scripts

### **Database Operations (with MCP):**
- ✅ Query databases in natural language
- ✅ Analyze data
- ✅ Create migrations
- ✅ Optimize queries

### **External Services (with MCP):**
- ✅ GitHub (PRs, issues, repos)
- ✅ Sentry (error monitoring)
- ✅ Slack (notifications)
- ✅ AWS, GCP (cloud services)

---

## ❌ What Claude Code Cannot Do

### **It Will NOT:**
- ❌ Deploy automatically to cloud services
- ❌ Access files outside your project
- ❌ Run commands without showing you
- ❌ Make changes without explaining
- ❌ Write perfect code (always review!)

### **You Still Need To:**
- ✅ Review all generated code
- ✅ Understand architectural decisions
- ✅ Test the application
- ✅ Handle production deployments
- ✅ Make final technical choices

---

## 🎯 Built-in Slash Commands

### **Essential Commands:**

| Command | What It Does |
|---------|--------------|
| `/help` | Show all available commands |
| `/clear` | Clear conversation history |
| `/model` | Switch AI models |
| `/review` | Review recent code changes |
| `/exit` | Exit Claude Code |

### **Debugging Commands:**

| Command | What It Does |
|---------|--------------|
| `/bug` | Report a bug to Anthropic |
| `/logs` | Show session logs |
| `/tools` | List available tools |

---

## 📁 Custom Slash Commands

### **Creating Commands:**

**1. Create directory:**
```bash
mkdir -p .claude/commands
```

**2. Create command file:**
`.claude/commands/test.md`

```markdown
---
description: Run tests and show summary
---

Run the test suite:

```bash
npm test
```

Analyze the output and show me:
- Total tests passed/failed
- Failed test details
- Coverage percentage if available
```

**3. Use it:**
```
You> /test
```

### **Useful Command Templates:**

**.claude/commands/deploy.md**
```markdown
---
description: Deploy to production
allowed_tools: [Bash, Read]
---

1. Run tests first
2. If tests pass, ask for confirmation
3. Deploy to Railway: `railway up`
4. Show deployment URL
```

**.claude/commands/review.md**
```markdown
---
description: Review recent changes
---

Show me recent git changes and review for:
- Potential bugs
- Security issues
- Performance concerns
- Code style consistency
```

**.claude/commands/db-backup.md**
```markdown
---
description: Backup database
---

Create a database backup with timestamp:
```bash
pg_dump mydb > backup_$(date +%Y%m%d_%H%M%S).sql
```

Verify the backup file was created successfully.
```

---

## 🤖 Subagents

### **What Are Subagents?**
Specialized Claude instances with specific expertise.

### **Creating a Subagent:**

```
You> /agents
```

Choose "Create new agent"

**Example: Security Auditor**
- **Name:** security-auditor
- **Description:** Finds security vulnerabilities in code
- **System Prompt:**
  ```
  You are a security expert. Review code for:
  - SQL injection
  - XSS vulnerabilities
  - Authentication flaws
  - Secrets in code
  - Insecure dependencies

  Provide actionable fixes with code examples.
  ```
- **Tools:** Read, Grep, Bash

### **Using Subagents:**
```
You> Ask my security-auditor to review the authentication code
```

### **Useful Subagent Ideas:**

**Performance Optimizer:**
```
Specializes in: Slow queries, memory leaks, algorithmic efficiency
```

**Test Writer:**
```
Specializes in: Writing comprehensive tests with edge cases
```

**Documentation Generator:**
```
Specializes in: Clear technical docs, README files, API documentation
```

**API Designer:**
```
Specializes in: REST API best practices, OpenAPI specs, versioning
```

---

## ⚙️ Configuration

### **Settings File Location:**
```
~/.claude/settings.json
```

### **Basic Configuration:**
```json
{
  "model": "claude-3-5-sonnet-20241022",
  "temperature": 0.7,
  "maxTokens": 4096
}
```

### **With Hooks:**
```json
{
  "hooks": {
    "preToolUse": {
      "tools": ["Write", "Edit"],
      "command": "npm run lint:fix",
      "description": "Auto-format before writing"
    },
    "sessionStart": {
      "command": "git status",
      "description": "Show git status on start"
    }
  }
}
```

### **With MCP Servers:**
```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres",
               "postgresql://localhost/mydb"]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "your-token-here"
      }
    }
  }
}
```

---

## 🔌 MCP Servers Quick Setup

### **Popular MCP Servers:**

#### **PostgreSQL:**
```bash
npm install -g @modelcontextprotocol/server-postgres

# Add to settings.json:
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-postgres",
               "postgresql://user:pass@localhost/dbname"]
    }
  }
}

# Use it:
You> Show me all users who signed up today
```

#### **GitHub:**
```bash
npm install -g @modelcontextprotocol/server-github

# Add to settings.json:
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "ghp_your_token_here"
      }
    }
  }
}

# Use it:
You> Show me open issues on the main repo
You> Create a PR for this feature
```

#### **File System:**
```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem"]
    }
  }
}
```

### **Finding More MCP Servers:**
https://github.com/modelcontextprotocol/servers

---

## 🐛 Troubleshooting

### **Claude Code won't start:**
```bash
# Check installation
claude --version

# Reinstall if needed
npm install -g @anthropic-ai/claude-code

# Try with npx
npx @anthropic-ai/claude-code
```

### **"Not authenticated" error:**
```bash
claude auth login
```

### **Commands not working:**
```bash
# Check you're in the right directory
pwd

# Check Claude Code is running
claude
```

### **MCP server not connecting:**
```bash
# Test the MCP server directly
npx @modelcontextprotocol/server-postgres postgresql://localhost/mydb

# Check settings.json syntax
cat ~/.claude/settings.json | jq .

# Restart Claude Code
# (Exit and start again)
```

### **Custom command not showing:**
```bash
# Check file location
ls ~/.claude/commands/

# Check frontmatter syntax
cat ~/.claude/commands/mycommand.md

# Restart Claude Code
```

### **Code Claude created doesn't work:**
```
You> I'm getting this error: [paste error]
    Can you help me debug?

Claude> [Analyzes error and fixes]
```

---

## 📚 Common Workflows

### **Starting a New Project:**
```
You> I want to create a Node.js API with Express and PostgreSQL.
     Set up a professional project structure with:
     - Organized folders (routes, controllers, middleware)
     - Environment variables for config
     - Basic error handling
     - README with setup instructions

Claude> [Creates entire project structure]

You> Now create a simple health check endpoint at GET /health

Claude> [Implements endpoint]

You> Add a database connection and show me how to test it

Claude> [Adds database config and test instructions]
```

### **Debugging:**
```
You> My server is crashing with this error: [paste error]
     Here's what I changed recently: [describe changes]

Claude> Let me check your recent changes
        [Reads modified files]
        [Analyzes error]
        [Proposes fix]

You> Can you implement that fix?

Claude> [Fixes the issue]
```

### **Refactoring:**
```
You> The auth system in middleware/auth.js is getting complicated.
     Can you review it and suggest how to refactor?

Claude> [Reads and analyzes code]
        [Suggests improvements]

You> Let's implement suggestion #2 - separate concerns

Claude> [Refactors code]

You> Now update all the routes that use this middleware

Claude> [Updates routes]
```

### **Adding Tests:**
```
You> I need tests for the user controller. Use Jest and cover:
     - User registration
     - Login with correct credentials
     - Login with wrong password
     - Creating todo (authenticated)
     - Accessing todo without auth (should fail)

Claude> [Creates comprehensive test suite]

You> Run the tests and show me the results

Claude> [Runs tests, reports results]
```

---

## 💡 Pro Tips

### **1. Give Claude Context:**
```
✅ "I'm using Express with async/await, PostgreSQL with pg library,
    and JWT for auth. Add a new endpoint that..."

❌ "Add an endpoint"
```

### **2. Review Every Change:**
```
# After Claude makes changes:
You> Show me what files you modified

# Or check git:
git diff
```

### **3. Iterate Don't Regenerate:**
```
✅ "Can you update the login function to also return the user's profile?"

❌ "Regenerate the entire auth system with profile data"
```

### **4. Ask for Explanations:**
```
You> Can you explain why you used a try/catch here instead of
     a promise chain?

Claude> [Explains reasoning]
```

### **5. Use Git:**
```bash
# Before big changes:
git commit -am "Working state before refactor"

# If Claude's changes don't work:
git diff                    # See what changed
git checkout -- filename    # Revert one file
git reset --hard           # Revert everything
```

### **6. Break Down Complex Tasks:**
```
✅ Step 1: "Create the database schema"
✅ Step 2: "Create the model"
✅ Step 3: "Create the controller"
✅ Step 4: "Create the routes"

❌ "Build the entire user management system"
```

---

## 📖 Example Conversations

### **Full Feature Implementation:**

```
You> I want to add commenting functionality to my blog app.
     Users should be able to:
     - Add comments to blog posts
     - Reply to comments (nested one level)
     - Edit their own comments
     - Delete their own comments

     Let's start with the database schema.

Claude> I'll help you add commenting functionality. Let me design
        the database schema first.

        [Proposes schema with comments table]

        This schema supports:
        - Comments on posts
        - One level of nesting (replies)
        - User ownership tracking
        - Timestamps for created/updated

        Should I create the migration?

You> Yes, and also update the blog post model to include comment count

Claude> [Creates migration]
        [Updates post model]

        Migration created. Run: npm run migrate

        Next, shall I create the comment controller?

You> Yes, create the controller with all CRUD operations

Claude> [Creates controllers/commentController.js]

        Created controller with:
        - createComment (with parent_id for replies)
        - getCommentsByPost (nested structure)
        - updateComment (owner-only)
        - deleteComment (owner-only with cascade)

        Should I create the routes next?

You> Yes, and protect them so only authenticated users can comment

Claude> [Creates routes/comments.js with auth middleware]

        Routes created:
        - POST /api/posts/:postId/comments (authenticated)
        - GET /api/posts/:postId/comments (public)
        - PUT /api/comments/:id (authenticated, owner-only)
        - DELETE /api/comments/:id (authenticated, owner-only)

        Ready to test! Would you like me to create test data?

You> Yes, create a few sample comments and show me how to test the API

Claude> [Creates seed data]
        [Provides curl commands for testing]
```

---

## 🎓 Teaching Tips

### **For Instructors:**

**Show, Don't Tell:**
- ✅ Screen record actual Claude Code sessions
- ✅ Make mistakes and show recovery
- ✅ Ask Claude for explanations
- ✅ Review code together with students

**Set Expectations:**
- ✅ "Claude helps you write code faster"
- ✅ "You still review and understand everything"
- ✅ "AI makes mistakes - you catch them"
- ❌ "AI writes perfect code automatically"

**Encourage Good Habits:**
- ✅ Always review Claude's code
- ✅ Ask "why" questions
- ✅ Test incrementally
- ✅ Use git for safety
- ✅ Learn from the code generated

### **For Students:**

**Best Practices:**
1. Start with clear, specific requests
2. Give context about your project
3. Review every file Claude creates
4. Test changes immediately
5. Ask for explanations
6. Iterate and refine
7. Use git to track changes
8. Learn the patterns in generated code

**Common Mistakes:**
- ❌ Accepting code without reading it
- ❌ Not testing after changes
- ❌ Trying to build everything at once
- ❌ Not providing enough context
- ❌ Expecting perfection on first try

---

## 📞 Getting Help

### **Official Resources:**
- Documentation: https://docs.claude.com/claude-code
- Discord: https://discord.gg/anthropic
- GitHub: https://github.com/anthropics/anthropic-sdk-typescript

### **Ask Claude Code:**
```
You> I don't understand how [concept] works. Can you explain it?

You> What's the best way to [solve problem]?

You> Can you suggest improvements to this code?
```

### **Community:**
- Dev.to: Search for "claude-code"
- Stack Overflow: Tag `[claude-code]`
- Reddit: r/ClaudeAI

---

## 🚀 Quick Start Checklist

New to Claude Code? Follow these steps:

- [ ] Install: `npm install -g @anthropic-ai/claude-code`
- [ ] Authenticate: `claude auth login`
- [ ] Start in test project: `claude`
- [ ] Try: "Create a simple Express server"
- [ ] Review the code Claude creates
- [ ] Run the server
- [ ] Ask: "Add a /hello route"
- [ ] Test the new route
- [ ] Ask: "Explain how this route works"
- [ ] Experiment: Try asking for changes
- [ ] Success! You understand the basics

---

**Remember:** Claude Code is a **conversation partner**, not a command-line tool.
Talk naturally, iterate, and learn together! 🎉
