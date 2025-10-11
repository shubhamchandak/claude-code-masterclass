# 🚀 Claude Code Mastery: Beginner to Professional
## The Practical, Honest Guide to AI-Assisted Development

**Duration:** 4 hours | **Level:** Beginner-friendly | **Updated:** January 2025

---

## 📋 **WHAT THIS COURSE REALLY IS**

### **The Honest Truth About Claude Code:**

Claude Code is **NOT**:
- ❌ A magic command-line tool that deploys apps automatically
- ❌ A replacement for learning programming
- ❌ Something that writes perfect code without your input
- ❌ A tool that requires zero programming knowledge

Claude Code **IS**:
- ✅ An AI assistant that works in your terminal
- ✅ A conversational partner for writing code faster
- ✅ A tool that helps you learn while building
- ✅ A productivity multiplier for developers (beginner to expert)

### **What You'll Actually Achieve:**

By the end of this 4-hour course:
- 🎯 Build a complete full-stack todo application (React + Node.js + PostgreSQL)
- 🎯 Understand how to have effective conversations with Claude Code
- 🎯 Set up one database integration using MCP
- 🎯 Deploy your app to a real hosting platform
- 🎯 Create custom commands for your workflow
- 🎯 Know when to use AI and when to code yourself

**Most importantly:** You'll build real confidence in AI-assisted development.

---

## 🎯 **WHO THIS COURSE IS FOR**

### **Perfect if you:**
- ✅ Know basic JavaScript (variables, functions, if/else)
- ✅ Have used npm or node before (even just once)
- ✅ Understand basic HTML/CSS concepts
- ✅ Want to build things faster without sacrificing quality
- ✅ Are curious about AI but skeptical of hype

### **Not quite ready if:**
- ⚠️ You've never written code before (take a basic JavaScript course first)
- ⚠️ You're looking for "no-code" solutions (this is still programming!)
- ⚠️ You expect AI to do 100% of the work (you'll still code a lot!)

---

## ⚡ **SETUP: 10 MINUTES, NO MORE!**

We're keeping this brutally simple. Install only what you need, when you need it.

### **Step 1: Install Node.js (2 minutes)**

```bash
# Download and install from https://nodejs.org
# Choose the LTS (Long Term Support) version

# Verify it worked:
node --version    # Should show v18 or higher
npm --version     # Should show a version number
```

### **Step 2: Install Claude Code (3 minutes)**

**Choose ONE method:**

#### **Option A: NPM (Recommended for most)**
```bash
npm install -g @anthropic-ai/claude-code
```

#### **Option B: Direct Binary (If npm doesn't work)**
Visit https://docs.claude.com/claude-code and download for your OS

### **Step 3: Authenticate (3 minutes)**

```bash
claude auth login
# This opens your browser to authenticate
# Sign in with your Claude account (free or Pro)
```

### **Step 4: Test It Works (2 minutes)**

```bash
# Create a test folder
mkdir claude-test
cd claude-test

# Start Claude Code
claude
```

You should see:
```
Claude Code CLI
Connected to Claude 3.5 Sonnet

claude>
```

Type: `Hello! Can you help me learn Claude Code?`

If Claude responds, **you're ready!** 🎉

---

## 💡 **UNDERSTANDING CLAUDE CODE'S INTERFACE**

### **How Claude Code Actually Works**

Let me show you what really happens when you use Claude Code:

```bash
$ cd my-project
$ claude

# You're now in an interactive session - like a chat, but in your terminal
```

**You type naturally:**
```
You> I need to create a simple Express server with one route
```

**Claude responds AND takes action:**
```
Claude> I'll help you create an Express server. Let me set up the project structure.

[Claude uses the Write tool to create server.js]
[Claude uses the Bash tool to run: npm init -y]
[Claude uses the Bash tool to run: npm install express]

I've created a basic Express server in server.js with a GET / route.
Would you like me to add more routes or features?
```

### **Key Insight: Claude Code is Conversational + Action**

Unlike ChatGPT (just chat) or GitHub Copilot (just autocomplete), Claude Code:
1. **Understands** your request through conversation
2. **Plans** what needs to be done
3. **Acts** by creating/editing files and running commands
4. **Explains** what it did and asks for feedback

---

## 📚 **COURSE STRUCTURE**

### **Module 0: Mastering Claude Code Conversations** *(30 minutes)*
Learn the fundamental skill: how to talk to Claude Code effectively
- Understanding the interface
- Effective prompting patterns
- Reading Claude's responses
- When to guide vs. when to let Claude decide

### **Module 1: Your First Real Project - Todo App Backend** *(45 minutes)*
Build a working REST API through conversation
- Setting up Express and PostgreSQL
- Creating routes with Claude's help
- Testing your API
- Understanding what Claude did

### **Module 2: Frontend with React** *(45 minutes)*
Add a React frontend to your todo app
- Creating components through conversation
- Connecting to your API
- Styling with Claude's assistance
- Real-time feedback and iteration

### **Module 3: Database Power with MCP** *(30 minutes)*
Connect Claude directly to your database
- Setting up PostgreSQL MCP server
- Querying your database through conversation
- Database design with AI assistance
- Understanding MCP's power

### **Module 4: Making It Professional** *(45 minutes)*
Add authentication, testing, and deployment
- JWT authentication setup
- Writing tests with Claude
- Deploying to Railway/Render
- Environment configuration

### **Module 5: Advanced Workflows** *(45 minutes)*
Level up your Claude Code usage
- Custom slash commands
- Subagents for specialized tasks
- Hooks for automation
- Multi-file refactoring

---

# 🎓 **MODULE 0: MASTERING CLAUDE CODE CONVERSATIONS**
## Duration: 30 minutes

---

## **0.1: The Claude Code Interface Deep Dive** *(10 minutes)*

### **Starting a Session**

```bash
$ cd your-project-folder
$ claude

# You'll see:
Claude Code CLI v1.x.x
Project: /Users/you/your-project-folder
Model: claude-3-5-sonnet-20241022

Ready to help! What would you like to work on?

claude>
```

**Understanding the prompt:**
- `claude>` means Claude is waiting for your input
- You can type naturally, like chatting
- Press Enter to send your message
- Claude will respond and potentially take actions

### **What Claude Can See**

**Important:** Claude Code can:
- ✅ Read any file in your project (when you ask it to)
- ✅ See your project structure
- ✅ Run terminal commands
- ✅ Create, edit, and delete files
- ✅ Access your git history
- ✅ Connect to external services (via MCP)

**It cannot:**
- ❌ See files outside your project folder (unless you explicitly allow)
- ❌ Access your browser or other apps
- ❌ Run commands without showing you first
- ❌ Deploy to cloud services directly (it helps you write deployment code)

### **Reading Claude's Responses**

Claude's responses have a pattern:

```
Claude> I'll help you create that feature. Let me check your existing code first.

[Reading app.js]
[Reading routes/users.js]

I can see you're using Express with async/await. I'll create the new endpoint
following your existing patterns.

[Writing routes/todos.js]
[Editing app.js to import the new route]

I've added the todos endpoint at /api/todos with GET and POST methods.
The code follows your existing error handling patterns.

Would you like me to add PUT and DELETE methods as well?
```

**Let's break this down:**

1. **Acknowledgment**: "I'll help you create that feature"
2. **Planning**: "Let me check your existing code first"
3. **Actions in brackets**: `[Reading app.js]` - Claude tells you what files it's touching
4. **Explanation**: Describes what it did and why
5. **Next steps**: Asks what to do next

**This is GOLD:** Claude shows you its actions in real-time!

---

## **0.2: Effective Prompting Patterns** *(12 minutes)*

### **Pattern 1: The Context-First Prompt**

❌ **Weak prompt:**
```
You> Create a user registration endpoint
```

✅ **Strong prompt:**
```
You> I'm building a Node.js API with Express and PostgreSQL. I need to add
     user registration with email validation, password hashing, and JWT token
     generation. Can you help me create this endpoint following REST best practices?
```

**Why it's better:**
- Specifies the tech stack
- Mentions specific requirements (email validation, hashing, JWT)
- Asks for best practices
- Gives Claude context to make better decisions

### **Pattern 2: The Iterative Refinement**

Don't expect perfection on the first try. Refine through conversation:

```
You> Create a login form component in React

Claude> [Creates basic login form]

You> Can you add form validation and show error messages?

Claude> [Adds validation logic and error states]

You> Make it match our design system - use the Button and Input
     components from src/components/ui

Claude> [Refactors to use existing components]

You> Perfect! Now add loading state while the login request is processing

Claude> [Adds loading state and disabled button during submission]
```

**This is how professionals use Claude Code!** Small, focused requests that build on each other.

### **Pattern 3: The "Show Me First" Pattern**

When working with existing code:

```
You> I want to refactor the authentication logic, but first can you read through
     auth.js and explain how it currently works?

Claude> [Reads auth.js and provides explanation]

        Your current auth system uses JWT with...
        The login flow is...
        Potential issues I notice...

You> Great! Now let's refactor it to use refresh tokens

Claude> [Makes changes based on understanding of existing code]
```

**Why this works:** Claude understands your codebase before making changes.

### **Pattern 4: The Constraint-Driven Prompt**

Give Claude constraints to get better results:

```
You> Add error handling to this API, but:
     - Use try/catch with async/await (no .then/.catch)
     - Return consistent JSON error format: {error, message, status}
     - Log errors to console with timestamps
     - Don't use any external logging libraries
```

**Result:** Code that matches YOUR style and requirements.

### **Pattern 5: The Learning Prompt**

Use Claude to teach you while it codes:

```
You> I need to implement pagination for this API endpoint. Can you add it,
     and explain how pagination works so I understand it?

Claude> I'll add pagination and explain each part...

        [Implements pagination]

        Here's how pagination works:
        1. The client sends 'page' and 'limit' query parameters...
        2. We calculate the offset: (page - 1) * limit...
        3. We use SQL LIMIT and OFFSET to fetch...

        This prevents loading all records at once, improving performance.
```

---

## **0.3: Real Conversation Examples** *(8 minutes)*

### **Example 1: Starting a New Project**

```
You> I want to create a new Express API for a book library.
     It should have endpoints for books and authors.
     Let's start with project setup.

Claude> I'll help you set up a new Express API project for a book library.

        [Writing package.json]
        [Writing server.js]
        [Creating folder structure: routes/, models/, middleware/]

        I've created the basic structure with:
        - Express server on port 3000
        - Folders organized by feature (routes, models, middleware)
        - Basic error handling middleware

        Would you like me to:
        1. Set up the database connection next?
        2. Create the books and authors routes?
        3. Add any specific middleware (CORS, helmet, etc.)?

You> Let's set up PostgreSQL connection and create the books route first

Claude> [Creates database connection and books route]

        I've added:
        - PostgreSQL connection using pg library
        - Environment variable for DATABASE_URL
        - GET /api/books endpoint with pagination
        - POST /api/books endpoint with validation

        You'll need to:
        1. Create a .env file with DATABASE_URL
        2. Run: npm install express pg dotenv
        3. Create the books table in your database

        Would you like me to generate the SQL for creating the books table?

You> Yes please, and also show me how to test these endpoints

Claude> [Generates SQL and test examples]
```

**Notice:**
- Claude plans before acting
- Shows what files it creates/modifies
- Asks what to do next
- Tells you manual steps needed
- Iterative progress

### **Example 2: Debugging with Claude**

```
You> I'm getting an error when I try to create a new book.
     Here's the error: "Cannot read property 'title' of undefined"

Claude> Let me check the POST /api/books endpoint code.

        [Reading routes/books.js]

        I found the issue! On line 23, you're accessing req.body.title,
        but your Express app isn't configured to parse JSON bodies.

        You need to add this to server.js:

        app.use(express.json());

        This middleware parses incoming JSON requests.

        [Showing where to add it in server.js]

You> Can you add that for me?

Claude> [Edits server.js to add express.json() middleware]

        Done! The middleware is now added before your routes.
        Try creating a book again - it should work now.
```

**Key Learning:** Claude can debug by reading your code and error messages.

### **Example 3: Understanding Existing Code**

```
You> I just joined a project and I'm confused about how authentication works.
     Can you explain the auth flow by reading the code?

Claude> I'll analyze your authentication system.

        [Reading middleware/auth.js]
        [Reading routes/auth.js]
        [Reading models/User.js]

        Here's how your auth system works:

        1. **Registration** (POST /api/auth/register):
           - User sends email and password
           - Password is hashed using bcrypt (cost factor 10)
           - User record created in database
           - JWT token generated and returned

        2. **Login** (POST /api/auth/login):
           - User sends credentials
           - System checks email exists
           - Compares hashed password
           - Returns JWT if valid

        3. **Protected Routes**:
           - Use auth.js middleware
           - Middleware checks for Bearer token in headers
           - Verifies JWT signature
           - Adds user object to req.user

        The JWT secret is stored in environment variables (good practice!).
        Tokens expire after 24 hours.

        Would you like me to explain any specific part in more detail?
```

---

## **💡 KEY TAKEAWAYS FROM MODULE 0**

### **Golden Rules for Claude Code:**

1. **Start conversations, not commands**
   - Don't think in terms of CLI flags
   - Have a dialogue about what you want to build

2. **Give context early**
   - Mention your tech stack
   - Explain your project structure
   - Share your coding preferences

3. **Iterate and refine**
   - First attempt is rarely perfect
   - Ask for changes, improvements, alternatives
   - Build features incrementally

4. **Let Claude read first**
   - Before making changes, ask Claude to understand existing code
   - This prevents breaking existing patterns

5. **Learn while you build**
   - Ask "why" questions
   - Request explanations
   - Use Claude as a teaching tool

### **Common Beginner Mistakes:**

❌ Treating Claude like Google (one-shot questions)
✅ Having ongoing conversations

❌ Accepting first response without review
✅ Reviewing code and asking for changes

❌ Trying to build everything at once
✅ Breaking down into small steps

❌ Not reading what files Claude modified
✅ Checking each change Claude makes

---

## **🎯 QUICK PRACTICE EXERCISE**

Before moving to Module 1, try this 5-minute exercise:

1. Start Claude Code in an empty folder
2. Have this conversation:

```
You> Let's create a simple "Hello World" Express server.
     Can you set it up and explain each part?

[Let Claude respond and create files]

You> Can you add a route that returns the current time in JSON format?

[Let Claude add it]

You> Now add error handling for 404 routes

[Let Claude implement it]
```

3. Review each file Claude created
4. Run the server: `node server.js`
5. Test it: Open browser to http://localhost:3000

**Did it work?** Congratulations! You just had your first productive Claude Code conversation. 🎉

**Next up:** Let's build a real full-stack application!

---

# 🎓 **MODULE 1: YOUR FIRST REAL PROJECT - TODO APP BACKEND**
## Duration: 45 minutes

---

## **What We're Building**

A production-ready REST API with:
- ✅ CRUD operations for todos (Create, Read, Update, Delete)
- ✅ PostgreSQL database
- ✅ Input validation
- ✅ Error handling
- ✅ Organized code structure

**Why a todo app?** It covers 80% of real-world API patterns without complexity overload.

---

## **1.1: Project Setup Through Conversation** *(10 minutes)*

### **Starting the Project**

```bash
# Create and navigate to project folder
mkdir todo-api
cd todo-api

# Start Claude Code
claude
```

### **Your First Conversation**

**You:**
```
I want to build a REST API for a todo application using Node.js, Express,
and PostgreSQL. The API should handle:
- Creating new todos
- Getting all todos
- Updating a todo (mark as complete, edit title)
- Deleting a todo

Let's start by setting up the basic Express server with a good folder structure
for a professional project. Use environment variables for configuration.
```

**Claude will:**
1. Create package.json
2. Set up server.js
3. Create folder structure (routes/, controllers/, config/)
4. Add .env file template
5. Show you what to install

**Watch for Claude's response like:**
```
Claude> I'll help you set up a professional Express API for your todo app.

[Writing package.json]
[Writing server.js]
[Writing .env.example]
[Creating folders: routes/, controllers/, config/]

I've set up the project structure with:
- Express server configured on port 3000 (from env variables)
- Organized folder structure for scalability
- Basic error handling middleware
- CORS and JSON parsing enabled

Next steps:
1. Run: npm install
2. Copy .env.example to .env and add your configuration
3. Shall I create the database configuration next?
```

### **Continue the Conversation:**

**You:**
```
Yes, let's set up the PostgreSQL database configuration.
Use the 'pg' library and connection pooling for better performance.
```

**Claude will:**
- Create config/database.js with connection pool
- Add database helper functions
- Update .env.example with DATABASE_URL

### **What You Should Do NOW:**

1. **Review the files Claude created:**
```bash
# In a new terminal (keep Claude Code running)
ls -la
cat server.js
cat config/database.js
```

2. **Install dependencies:**
```bash
npm install
```

3. **Set up environment:**
```bash
cp .env.example .env
# Edit .env and add your DATABASE_URL
```

---

## **1.2: Database Setup** *(8 minutes)*

### **Installing PostgreSQL (if needed)**

**Choose your method:**

**Mac:**
```bash
brew install postgresql@15
brew services start postgresql@15
createdb todo_app
```

**Windows:**
Download from: https://www.postgresql.org/download/windows/

**Easy Alternative (Recommended for Beginners):**
Use a free hosted PostgreSQL:
- Supabase: https://supabase.com (free tier)
- ElephantSQL: https://www.elephantsql.com (free tier)

**Get your connection string and add to .env:**
```
DATABASE_URL=postgresql://username:password@localhost:5432/todo_app
```

### **Creating the Database Schema**

**Back in Claude Code:**

**You:**
```
Now let's create the database schema. I need a 'todos' table with:
- id (auto-incrementing primary key)
- title (text, required)
- description (text, optional)
- completed (boolean, default false)
- created_at (timestamp)
- updated_at (timestamp)

Can you create the SQL migration file and a script to run it?
```

**Claude will:**
- Create migrations/001_create_todos_table.sql
- Create scripts to run migrations
- Add migration runner to package.json

**Run the migration:**
```bash
npm run migrate
# or
node migrations/run.js
```

**Verify it worked:**
```bash
# Connect to your database
psql -d todo_app

# Check the table
\dt
\d todos

# Exit
\q
```

---

## **1.3: Building the API Endpoints** *(20 minutes)*

### **Creating the Controller**

**You:**
```
Let's create the todos controller with these functions:
- getAllTodos: Get all todos, optionally filter by completed status
- getTodoById: Get a single todo by ID
- createTodo: Create a new todo (validate that title is not empty)
- updateTodo: Update todo title, description, or completed status
- deleteTodo: Delete a todo by ID

Use async/await and proper error handling. Return appropriate HTTP status codes.
```

**Claude will create:** `controllers/todosController.js`

**You should:**
```bash
# Review the controller
cat controllers/todosController.js
```

**Key things to check:**
- ✅ Are all functions async?
- ✅ Is there try/catch error handling?
- ✅ Are HTTP status codes correct? (200, 201, 404, 500)
- ✅ Is input validation present?

### **Creating the Routes**

**You:**
```
Now create the routes file that connects these controller functions:
- GET /api/todos - getAllTodos
- GET /api/todos/:id - getTodoById
- POST /api/todos - createTodo
- PUT /api/todos/:id - updateTodo
- DELETE /api/todos/:id - deleteTodo

Use Express Router and export it so we can import in server.js
```

**Claude will create:** `routes/todos.js`

### **Connecting Routes to Server**

**You:**
```
Update server.js to use the todos routes at /api/todos
```

**Claude will edit server.js to add the route**

---

## **1.4: Testing Your API** *(7 minutes)*

### **Start the server:**
```bash
npm run dev
# or
node server.js
```

You should see:
```
Server running on port 3000
Database connected
```

### **Test with Claude's Help**

**You:**
```
The server is running. Can you show me how to test each endpoint using curl?
Give me example commands for creating, reading, updating, and deleting todos.
```

**Claude will provide curl commands like:**

```bash
# Create a todo
curl -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"title": "Learn Claude Code", "description": "Build a todo API"}'

# Get all todos
curl http://localhost:3000/api/todos

# Get specific todo (replace 1 with actual ID)
curl http://localhost:3000/api/todos/1

# Update todo
curl -X PUT http://localhost:3000/api/todos/1 \
  -H "Content-Type: application/json" \
  -d '{"completed": true}'

# Delete todo
curl -X DELETE http://localhost:3000/api/todos/1
```

**Run these commands and verify they work!**

### **Alternative: Use a GUI Tool**

**You:**
```
Can you create a simple HTML page to test the API instead of using curl?
Include buttons for each operation.
```

**Claude will create:** `public/test.html` (simple UI for testing)

Open in browser: http://localhost:3000/test.html

---

## **1.5: Adding Validation and Error Handling** *(5 minutes)*

### **Improve Input Validation**

**You:**
```
I want to add better input validation:
- Title must be between 1 and 200 characters
- Description max 1000 characters
- Completed must be a boolean
- Return clear error messages when validation fails

Can you add a validation middleware?
```

**Claude will:**
- Create middleware/validation.js
- Update routes to use validation
- Return helpful error messages

**Test the validation:**
```bash
# Try to create todo without title
curl -X POST http://localhost:3000/api/todos \
  -H "Content-Type: application/json" \
  -d '{"description": "No title"}'

# Should get validation error
```

---

## **🎯 MODULE 1 CHECKPOINT**

### **What You've Accomplished:**

✅ Set up a professional Express project structure
✅ Connected to PostgreSQL database
✅ Created a complete REST API with CRUD operations
✅ Added validation and error handling
✅ Tested all endpoints

### **Your Project Structure Should Look Like:**

```
todo-api/
├── config/
│   └── database.js
├── controllers/
│   └── todosController.js
├── middleware/
│   └── validation.js
├── migrations/
│   └── 001_create_todos_table.sql
├── routes/
│   └── todos.js
├── .env
├── .env.example
├── package.json
└── server.js
```

### **Key Learning Points:**

1. **Conversation-driven development works!**
   - You described what you wanted
   - Claude created the structure
   - You reviewed and tested

2. **Iterative refinement is natural**
   - Started simple
   - Added features incrementally
   - Improved with validation

3. **Claude shows you what it's doing**
   - Every file creation is visible
   - You can review before accepting
   - You learn by seeing the code

### **Before Moving to Module 2:**

Make sure:
- [ ] Server starts without errors
- [ ] Database connection works
- [ ] All CRUD operations work
- [ ] Validation returns proper errors
- [ ] You understand the code structure

**Next up:** Building a React frontend to interact with this API!

---

# 🎓 **MODULE 2: REACT FRONTEND**
## Duration: 45 minutes

---

## **What We're Building**

A clean, functional React frontend with:
- ✅ List of todos with filter (all/active/completed)
- ✅ Add new todo form
- ✅ Mark todos as complete
- ✅ Delete todos
- ✅ Real-time updates with your API

---

## **2.1: React Project Setup** *(8 minutes)*

### **Creating React App**

**In a new terminal (keep your API running):**

```bash
# Go back to parent directory
cd ..

# Create React app
npx create-react-app todo-frontend
cd todo-frontend
```

**Start Claude Code in the React project:**
```bash
claude
```

### **Your Conversation:**

**You:**
```
I have a todo API running on http://localhost:3000/api/todos
I want to build a React frontend that connects to it.

The API has these endpoints:
- GET /api/todos - get all todos
- POST /api/todos - create todo (body: {title, description})
- PUT /api/todos/:id - update todo (body: {completed: boolean})
- DELETE /api/todos/:id - delete todo

Let's start by creating an API service file that handles all HTTP requests
to the backend. Use fetch API and handle errors properly.
```

**Claude will:**
- Create src/services/api.js with all API functions
- Add error handling
- Configure base URL

**Review the file:**
```bash
cat src/services/api.js
```

You should see functions like:
- `fetchTodos()`
- `createTodo(title, description)`
- `updateTodo(id, data)`
- `deleteTodo(id)`

---

## **2.2: Building Components** *(20 minutes)*

### **Todo List Component**

**You:**
```
Create a TodoList component that:
- Fetches todos when component mounts
- Displays todos in a list
- Shows loading state while fetching
- Shows error message if fetch fails
- Each todo should show: title, description, completed checkbox, delete button

Use React hooks (useState, useEffect).
```

**Claude will create:** `src/components/TodoList.js`

### **Add Todo Form Component**

**You:**
```
Create an AddTodo component with a form that:
- Has inputs for title and description
- Has a submit button
- Validates title is not empty before submitting
- Calls the API to create todo
- Shows success/error messages
- Clears form after successful creation
```

**Claude will create:** `src/components/AddTodo.js`

### **Todo Item Component**

**You:**
```
Create a TodoItem component to display a single todo with:
- Title and description
- Checkbox to toggle completed status (calls API on change)
- Delete button (calls API and removes from list)
- Different styling for completed todos (gray text, strikethrough)
- Loading state while updating/deleting
```

**Claude will create:** `src/components/TodoItem.js`

---

## **2.3: Connecting Components** *(10 minutes)*

### **Update App.js**

**You:**
```
Update App.js to:
- Import TodoList and AddTodo components
- Display them in a clean layout
- Add a header "My Todo App"
- Use simple CSS for a clean look (centered, max-width 600px, padding)
```

**Claude will update:** `src/App.js` and `src/App.css`

### **Test Your Frontend**

```bash
# Make sure your API is still running on port 3000
# In the React project:
npm start
```

**Browser should open to http://localhost:3001**

**Test these flows:**
1. ✅ Add a new todo - should appear in list
2. ✅ Check the checkbox - should update completed status
3. ✅ Delete a todo - should remove from list
4. ✅ Refresh page - todos should persist (from database)

---

## **2.4: Adding Polish** *(7 minutes)*

### **Filter Todos**

**You:**
```
Add filter buttons at the top of TodoList:
- "All" - show all todos
- "Active" - show only incomplete todos
- "Completed" - show only completed todos

The active filter button should be highlighted.
```

**Claude will:**
- Update TodoList with filter state
- Add filter buttons
- Add CSS for active button

### **Empty States**

**You:**
```
Add better empty states:
- When there are no todos: "No todos yet! Add one above."
- When filter shows no results: "No {filter} todos"
- Make these messages centered and styled nicely
```

### **Loading and Error States**

**You:**
```
Improve the loading and error states:
- Show a spinner while loading todos
- Show friendly error messages if API fails
- Add a "Retry" button on errors
```

---

## **🎯 MODULE 2 CHECKPOINT**

### **What You've Accomplished:**

✅ Created a complete React frontend
✅ Connected to your backend API
✅ Implemented all CRUD operations in the UI
✅ Added filtering and better UX
✅ Handled loading and error states

### **Your React Project Structure:**

```
todo-frontend/
├── src/
│   ├── components/
│   │   ├── TodoList.js
│   │   ├── TodoItem.js
│   │   └── AddTodo.js
│   ├── services/
│   │   └── api.js
│   ├── App.js
│   ├── App.css
│   └── index.js
└── package.json
```

### **Try This Challenge:**

Ask Claude to add one of these features:
1. Edit todo title/description inline
2. Due dates for todos
3. Priority levels (high/medium/low)
4. Sort todos by date created

**Example:**
```
You> Can you add the ability to edit a todo's title inline?
     When I click on the title, it should become an input field.
     On blur or Enter, it should save the changes.
```

**Next up:** Supercharging your workflow with MCP database integration!

---

# 🎓 **MODULE 3: DATABASE POWER WITH MCP**
## Duration: 30 minutes

---

## **What is MCP (Model Context Protocol)?**

MCP lets Claude Code connect to external services directly. Instead of writing code to query your database, you can **ask Claude in natural language** and it queries for you!

**Example:**
```
You> Show me all completed todos from the last week

Claude> [Queries database through MCP]

        Found 12 completed todos from the last week:
        1. "Learn Claude Code" - completed 2 days ago
        2. "Build todo API" - completed 3 days ago
        ...
```

---

## **3.1: Setting Up PostgreSQL MCP Server** *(10 minutes)*

### **Install the MCP Server**

**In your terminal:**
```bash
npm install -g @modelcontextprotocol/server-postgres
```

### **Configure Claude Code**

**You:**
```
I want to configure Claude Code to connect to my PostgreSQL database
so I can query it directly through conversation. My database connection
string is: postgresql://localhost:5432/todo_app

Can you help me set up the MCP configuration?
```

**Claude will guide you:**

1. **Create/edit** `.claude/settings.json` in your home directory:

```json
{
  "mcpServers": {
    "postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://localhost:5432/todo_app"
      ]
    }
  }
}
```

2. **Restart Claude Code:**
```bash
# Exit current session (Ctrl+C or type 'exit')
# Start again
claude
```

3. **Verify MCP is connected:**

**You:**
```
Can you connect to my PostgreSQL database and show me the todos table structure?
```

**Claude should:**
- Use the MCP connection
- Show you the table schema
- Confirm connection is working

---

## **3.2: Querying Database Through Conversation** *(12 minutes)*

### **Natural Language Database Queries**

Now you can ask database questions in plain English!

**Try these:**

**You:**
```
How many todos are in the database total?
```

**Claude:**
```
[Queries: SELECT COUNT(*) FROM todos]

There are 8 todos in your database.
```

---

**You:**
```
Show me all incomplete todos ordered by creation date
```

**Claude:**
```
[Queries: SELECT * FROM todos WHERE completed = false ORDER BY created_at DESC]

Incomplete todos:
1. "Learn MCP integration" - created today at 10:23 AM
2. "Build React components" - created yesterday at 3:45 PM
...
```

---

**You:**
```
What percentage of todos are completed?
```

**Claude:**
```
[Runs aggregation query]

Completion rate: 62.5%
- Completed: 5 todos
- Incomplete: 3 todos
- Total: 8 todos
```

---

### **Database Analysis**

**You:**
```
Analyze my todo completion patterns. When do I complete most todos?
What's my average time to completion?
```

**Claude will:**
- Query created_at and completed_at timestamps
- Calculate patterns
- Present insights

---

### **Database Modifications**

**You:**
```
I want to add a 'priority' column to the todos table (low, medium, high).
Can you:
1. Write the migration SQL
2. Update the table
3. Update a few existing todos with different priorities
```

**Claude will:**
- Generate ALTER TABLE SQL
- Execute it through MCP
- Show you the changes

**Verify in your API:**
```bash
# The API still works, database schema updated!
curl http://localhost:3000/api/todos
```

---

## **3.3: Advanced Database Operations** *(8 minutes)*

### **Complex Queries**

**You:**
```
Create a query that shows:
- Total todos created each day this month
- Completion rate per day
- Presented as a table
```

**Claude will:**
- Write complex SQL with date grouping
- Execute via MCP
- Format results nicely

### **Data Cleanup**

**You:**
```
Find and delete all completed todos older than 30 days
```

**Claude will:**
- Write DELETE query with date conditions
- Ask for confirmation before deleting
- Execute and report results

### **Database Insights**

**You:**
```
What should I index on the todos table for better performance?
Analyze the query patterns and suggest improvements.
```

**Claude will:**
- Analyze your table structure
- Suggest indexes
- Explain why each index helps

---

## **🎯 MODULE 3 CHECKPOINT**

### **What You've Learned:**

✅ MCP lets you query databases in natural language
✅ No need to write SQL for quick queries
✅ Claude can analyze data and provide insights
✅ Database schema changes through conversation
✅ Complex queries without remembering exact syntax

### **Real-World Use Cases:**

- **Debugging:** "Why is this user seeing an error?" → Claude queries and finds the issue
- **Analytics:** "What are our top features?" → Claude analyzes usage data
- **Data cleanup:** "Remove test data" → Claude identifies and cleans up
- **Schema evolution:** "Add a new field" → Claude creates migration

### **Important Notes:**

⚠️ **Security:** Only use MCP with databases you control
⚠️ **Production:** Be careful with DELETE/UPDATE commands - Claude will ask for confirmation
✅ **Convenience:** Perfect for development, analysis, and debugging

**Next up:** Making your app production-ready with auth, tests, and deployment!

---

# 🎓 **MODULE 4: MAKING IT PROFESSIONAL**
## Duration: 45 minutes

---

## **4.1: Adding Authentication** *(15 minutes)*

### **JWT Authentication Setup**

**Back in your API project:**

```bash
cd todo-api
claude
```

**You:**
```
I want to add JWT authentication to this API. Requirements:
- User registration with email and password
- Password hashing with bcrypt
- Login that returns JWT token
- Middleware to protect todo routes (user can only see their own todos)
- Add user_id column to todos table

Let's start with the user registration and login endpoints.
```

**Claude will:**
1. Create migrations/002_add_users_and_auth.sql
2. Create controllers/authController.js
3. Create middleware/auth.js
4. Create routes/auth.js
5. Update todos to be user-specific
6. Install bcrypt and jsonwebtoken

### **Testing Authentication**

**You:**
```
Show me how to test the new auth endpoints with curl
```

**Claude provides:**

```bash
# Register a new user
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "securepass123"}'

# Returns: {"token": "eyJhbGc...", "user": {...}}

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "securepass123"}'

# Use token to access todos
TOKEN="your-token-here"
curl http://localhost:3000/api/todos \
  -H "Authorization: Bearer $TOKEN"
```

**Test it works!**

---

## **4.2: Adding Tests** *(15 minutes)*

### **Setting Up Jest**

**You:**
```
I want to add automated tests for the API using Jest and supertest.
Start with tests for:
- Auth endpoints (register, login)
- Protected todo endpoints
- Validation errors

Set up a separate test database so tests don't affect development data.
```

**Claude will:**
1. Install jest and supertest
2. Create jest.config.js
3. Create tests/setup.js (test database config)
4. Create tests/auth.test.js
5. Create tests/todos.test.js
6. Add npm scripts for testing

### **Running Tests**

```bash
npm test
```

**You should see:**
```
 PASS  tests/auth.test.js
  ✓ User can register (45ms)
  ✓ User can login (38ms)
  ✓ Invalid credentials are rejected (22ms)

 PASS  tests/todos.test.js
  ✓ User can create todo (52ms)
  ✓ User can't see other user's todos (41ms)
  ✓ User can delete own todo (36ms)

Tests: 6 passed, 6 total
```

### **Writing More Tests**

**You:**
```
Add tests for edge cases:
- Empty title validation
- Invalid JWT tokens
- Updating non-existent todos
- SQL injection attempts
```

**Claude adds more test cases**

---

## **4.3: Deployment** *(15 minutes)*

### **Deploying to Railway**

**Why Railway?** Free tier, PostgreSQL included, easy setup, no credit card required.

**You:**
```
I want to deploy this API to Railway. Can you:
1. Create a Procfile for Railway
2. Update the database config to use Railway's DATABASE_URL
3. Create a setup script for initial migration
4. Tell me what environment variables I need to set
```

**Claude will:**
- Create Procfile
- Update database config for production
- Create production migration script
- List environment variables needed

### **Deployment Steps:**

1. **Create Railway account:** https://railway.app
2. **Install Railway CLI:**
```bash
npm install -g @railway/cli
railway login
```

3. **Initialize project:**
```bash
railway init
```

4. **Add PostgreSQL:**
```bash
railway add
# Choose PostgreSQL
```

5. **Set environment variables:**
```bash
railway variables set JWT_SECRET=your-super-secret-key-here
```

6. **Deploy:**
```bash
railway up
```

7. **Run migrations:**
```bash
railway run npm run migrate:prod
```

8. **Get your URL:**
```bash
railway domain
# Returns: https://your-app-name.railway.app
```

### **Testing Production API:**

```bash
# Replace with your Railway URL
API_URL="https://your-app-name.railway.app"

# Register
curl -X POST $API_URL/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "test@example.com", "password": "test123"}'

# Create todo
curl -X POST $API_URL/api/todos \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{"title": "Deployed with Claude Code!"}'
```

### **Deploying Frontend**

**In your React project:**

```bash
cd todo-frontend
claude
```

**You:**
```
I deployed my API to Railway at [YOUR_URL]. Update the API service
to use this URL in production, but localhost for development.
Then prepare this React app for deployment to Vercel.
```

**Claude will:**
- Update src/services/api.js with environment variable
- Create vercel.json config
- Add build scripts

**Deploy to Vercel:**

```bash
# Install Vercel CLI
npm install -g vercel

# Deploy
vercel
```

**Follow prompts, and you're live!** 🎉

---

## **🎯 MODULE 4 CHECKPOINT**

### **What You've Accomplished:**

✅ Added JWT authentication (users, login, register)
✅ Protected routes so users only see their own data
✅ Written automated tests with Jest
✅ Deployed backend to Railway with PostgreSQL
✅ Deployed frontend to Vercel
✅ **You have a LIVE, production todo app!**

### **Your Full Stack:**

```
Frontend (Vercel)
    ↓ HTTPS
Backend API (Railway)
    ↓ PostgreSQL connection
Database (Railway PostgreSQL)
```

### **Share Your App:**

You now have URLs like:
- Frontend: https://todo-app-username.vercel.app
- API: https://todo-api-username.railway.app

**This is a real, production application!**

---

# 🎓 **MODULE 5: ADVANCED WORKFLOWS**
## Duration: 45 minutes

---

## **5.1: Custom Slash Commands** *(15 minutes)*

Slash commands let you create shortcuts for repetitive tasks.

### **Creating Your First Command**

**You:**
```
I want to create a custom slash command called /test that runs
npm test and formats the output nicely. Where should I create this?
```

**Claude will guide you:**

1. **Create `.claude/commands/` directory**
2. **Create `.claude/commands/test.md`:**

```markdown
---
description: Run tests and show results
---

Run the test suite:

```bash
npm test
```

Show me a summary of:
- Total tests passed/failed
- Which test files were run
- Any failed tests with error details
```

**Using the command:**

```bash
claude

You> /test
```

**Claude will:**
- Run npm test
- Parse the output
- Show you a formatted summary

### **More Useful Commands**

**Create `/deploy` command:**

**You:**
```
Create a /deploy command that:
1. Runs tests
2. If tests pass, asks for confirmation
3. Deploys to Railway
4. Shows deployment status
```

**.claude/commands/deploy.md:**

```markdown
---
description: Deploy to production after running tests
---

Follow this deployment checklist:

1. Run tests:
```bash
npm test
```

2. If tests pass, show summary and ask: "Tests passed. Deploy to production? (yes/no)"

3. If confirmed, deploy:
```bash
git push railway main
```

4. Show deployment logs and final URL
```

### **Context-Aware Commands**

**Create `/review` command:**

**.claude/commands/review.md:**

```markdown
---
description: Review recent code changes
allowed_tools: [Read, Grep, Bash]
---

Review the most recent changes:

```bash
git diff HEAD~1
```

Analyze the changes for:
- Potential bugs
- Security issues
- Code style consistency
- Missing error handling
- Opportunities for improvement

Provide a checklist of issues found and suggestions.
```

**Try it:**
```
You> Make some changes to a file
You> /review
```

---

## **5.2: Subagents - Specialized AI Assistants** *(15 minutes)*

Subagents are separate Claude instances with specific expertise.

### **Creating a Security Auditor Subagent**

**You:**
```
I want to create a subagent specialized in security audits.
Show me how to create one using the /agents command.
```

**Claude guides you:**

```
You> /agents
```

Choose "Create new agent":

**Name:** security-auditor

**Description:** Specialized in finding security vulnerabilities in Node.js code

**System Prompt:**
```
You are a security expert specialized in Node.js applications.
When reviewing code, focus on:
- SQL injection vulnerabilities
- XSS and CSRF risks
- Authentication and authorization flaws
- Secrets in code
- Insecure dependencies
- API security best practices

Provide specific, actionable recommendations with code examples.
```

**Tools:** Read, Grep, Bash

### **Using Subagents**

**You:**
```
Ask my security-auditor to review the authentication code in
controllers/authController.js
```

**Claude:**
```
[Delegating to security-auditor subagent]

Security Auditor Analysis:
✅ Good: Using bcrypt for password hashing
⚠️  Issue: JWT secret in environment variable but no validation it's set
❌ Vulnerability: No rate limiting on login endpoint (brute force risk)
⚠️  Issue: No password strength requirements

Recommendations:
1. Add rate limiting...
2. Validate JWT_SECRET on startup...
3. Implement password complexity rules...
```

### **Other Useful Subagents**

**Performance Optimizer:**
```
System Prompt: You specialize in Node.js performance optimization.
Analyze code for slow queries, memory leaks, inefficient algorithms,
and suggest improvements with benchmarks.
```

**Test Writer:**
```
System Prompt: You specialize in writing comprehensive tests.
For any code, write Jest tests covering edge cases, error conditions,
and integration scenarios.
```

**Documentation Generator:**
```
System Prompt: You specialize in clear technical documentation.
Generate README files, API docs, and inline comments that are
beginner-friendly but technically accurate.
```

---

## **5.3: Hooks - Automation Triggers** *(15 minutes)*

Hooks automatically run commands at specific events.

### **Pre-Commit Hook Example**

**You:**
```
I want to set up a hook that automatically runs linting before
Claude commits code. How do I configure hooks?
```

**Create `.claude/settings.json`:**

```json
{
  "hooks": {
    "preToolUse": {
      "tools": ["Write", "Edit"],
      "command": "npm run lint:fix",
      "description": "Auto-format code before writing"
    }
  }
}
```

**Now whenever Claude writes or edits files, it auto-formats!**

### **Post-Test Hook**

```json
{
  "hooks": {
    "postToolUse": {
      "tools": ["Bash"],
      "command": "if echo \"$TOOL_OUTPUT\" | grep -q 'npm test'; then echo '✅ Tests passed!'; fi",
      "description": "Celebrate when tests pass"
    }
  }
}
```

### **Session Start Hook**

**Add to your workflow:**

```json
{
  "hooks": {
    "sessionStart": {
      "command": "git status && npm test",
      "description": "Show git status and test results on startup"
    }
  }
}
```

**Now every time you start Claude Code, it shows your project status!**

### **Security Hook**

```json
{
  "hooks": {
    "userPromptSubmit": {
      "command": "echo \"$PROMPT\" | grep -i 'delete\\|drop\\|truncate' && echo 'WARNING: Destructive operation requested!'",
      "description": "Warn about destructive database operations"
    }
  }
}
```

---

## **🎯 MODULE 5 CHECKPOINT**

### **What You've Mastered:**

✅ Custom slash commands for common workflows
✅ Subagents for specialized tasks
✅ Hooks for automation
✅ Advanced Claude Code configuration

### **Your Productivity Toolkit:**

**Commands:**
- `/test` - Run and summarize tests
- `/deploy` - Safe deployment workflow
- `/review` - Code review checklist
- `/security` - Security audit

**Subagents:**
- security-auditor - Find vulnerabilities
- performance-optimizer - Speed improvements
- test-writer - Comprehensive test coverage
- docs-generator - Beautiful documentation

**Hooks:**
- Auto-formatting on file changes
- Git status on session start
- Test celebrations
- Destructive operation warnings

**These are YOUR tools now.** Customize them for your workflow!

---

# 🎊 **COURSE COMPLETION**

---

## **What You've Accomplished**

In just 4 hours, you've:

✅ **Mastered Claude Code conversations** - You know how to prompt effectively
✅ **Built a full-stack application** - React + Node.js + PostgreSQL
✅ **Deployed to production** - Live app on Vercel + Railway
✅ **Added authentication** - Secure user system with JWT
✅ **Written tests** - Automated testing with Jest
✅ **Set up MCP** - Natural language database queries
✅ **Created custom commands** - Personalized workflow automation
✅ **Built subagents** - Specialized AI assistants
✅ **Configured hooks** - Automated actions

### **More Importantly:**

🧠 **You understand AI-assisted development**
- Not magic, but massive productivity boost
- Conversation-driven, iterative approach
- Review and refine, don't blindly accept

🚀 **You can build real applications**
- Full CRUD functionality
- Production deployment
- Security best practices
- Professional code structure

🛠️ **You have a personalized toolkit**
- Custom commands for YOUR workflow
- Specialized subagents for YOUR needs
- Automation hooks for YOUR patterns

---

## **What's Next?**

### **Practice Projects:**

1. **Blog Platform**
   - User authentication ✓ (you know this!)
   - Create/edit/delete posts
   - Comments system
   - Rich text editor

2. **E-commerce API**
   - Products and categories
   - Shopping cart
   - Stripe payment integration (MCP server exists!)
   - Order management

3. **Real-time Chat**
   - WebSocket integration
   - Message persistence
   - Online/offline status
   - File uploads

**Start any of these with Claude Code!**

### **Advanced Topics to Explore:**

- **More MCP Servers:**
  - GitHub (code reviews, issues, PRs)
  - Sentry (error monitoring)
  - Slack (notifications)
  - AWS (cloud infrastructure)

- **Advanced Subagents:**
  - API documentation generator
  - Database migration specialist
  - Accessibility auditor
  - SEO optimizer

- **Complex Workflows:**
  - Multi-repo management
  - Monorepo tooling
  - CI/CD pipeline automation
  - Infrastructure as code

---

## **Key Takeaways**

### **The Golden Rules:**

1. **Conversation > Commands**
   - Talk naturally, iterate, refine
   - Build trust through understanding

2. **Context is King**
   - Tell Claude about your project
   - Share your preferences
   - Review what it creates

3. **Incremental Progress**
   - Small steps compound
   - Test frequently
   - Refactor with confidence

4. **Learn While Building**
   - Ask "why" questions
   - Request explanations
   - Understand the code

5. **Customize Your Workflow**
   - Commands for common tasks
   - Subagents for specialized needs
   - Hooks for automation

---

## **Troubleshooting Guide**

### **Common Issues:**

**"Claude Code is giving generic solutions"**
→ Provide more context about your project structure and tech stack

**"The code doesn't work"**
→ Share the error message with Claude, ask it to debug

**"I don't understand what Claude generated"**
→ Ask: "Can you explain this code line by line?"

**"Claude made too many changes at once"**
→ Ask for smaller, incremental changes

**"How do I undo Claude's changes?"**
→ Use git: `git checkout -- filename` or `git reset`

### **Getting Unstuck:**

1. **Read the error message** - Claude can help interpret it
2. **Check file changes** - Review what Claude modified
3. **Ask Claude to debug** - Share errors in conversation
4. **Start fresh** - Create new file and rebuild incrementally
5. **Use subagents** - Let specialist review the issue

---

## **Resources**

### **Official Documentation:**
- Claude Code Docs: https://docs.claude.com/claude-code
- MCP Servers: https://github.com/modelcontextprotocol/servers
- Anthropic API: https://docs.anthropic.com

### **Community:**
- Claude Discord: https://discord.gg/anthropic
- GitHub Discussions: Search "claude-code"
- Dev.to tag: #claude-code

### **Continued Learning:**
- Build projects weekly
- Share your creations
- Contribute to open source with Claude Code
- Create your own MCP servers

---

## **Final Challenge**

**Build something uniquely yours!**

Start a new project right now:

```bash
mkdir my-app
cd my-app
claude
```

```
You> I want to build [YOUR IDEA]. It should [YOUR REQUIREMENTS].
     Let's start with [FIRST STEP].
```

**Then share it with the world!** Tweet, blog, open source.

---

## **Thank You!**

You're now equipped to use Claude Code professionally. The future of development is conversational, and you're at the forefront.

**Keep building, keep learning, keep pushing boundaries.**

**Remember:** Claude Code doesn't replace you—it amplifies you. You're still the architect, the decision-maker, the creative force.

**Now go build something amazing!** 🚀

---

