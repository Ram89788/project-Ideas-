# Software Requirements Specification (SRS)
## Project 50: Code Snippet Platform with Semantic Search

### 1. Project Description
A centralized knowledge base for engineering teams to store, share, and discover reusable code snippets. Unlike a basic text repository, it features a backend AI/Semantic Search engine. A developer can search for "how to parse a CSV" in plain English, and the system will return the exact Java or Python snippet that accomplishes that task, even if the words "parse" or "CSV" aren't in the snippet's title.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, Monaco Editor (Syntax highlighting, copy-to-clipboard functionality).
- **Backend:** Java Spring Boot (Vector database integration, NLP/Embeddings API, robust CRUD).
- **Scope:** Vector search, code parsing, IDE-like frontend interfaces, and team collaboration.

### 3. Functionalities (Minimum 25)

#### Snippet Management (Frontend)
1. **The Code Editor:** Integrate the Monaco Editor (VS Code core) to allow users to write or paste code with native syntax highlighting, auto-indentation, and bracket matching.
2. **Multi-File Snippets:** Allow a single "Snippet Post" to contain multiple files (e.g., `index.html`, `style.css`, and `app.js`) presented in a tabbed interface.
3. **Language Auto-Detection:** Automatically detect if the pasted code is Java, Python, or SQL and set the syntax highlighter accordingly.
4. **Metadata Form:** Inputs for Snippet Title, Description, Tags (e.g., `React`, `Authentication`), and visibility level (Private vs. Team).
5. **One-Click Copy:** A prominent button on every code block to instantly copy the raw text to the user's clipboard.
6. **Code Diff Viewer:** If a snippet is updated, provide a visual "diff" showing what lines changed from the previous version.

#### Semantic Search Engine (Spring Boot + AI)
7. **Vector Embeddings Integration:** When a snippet is saved, the backend sends the code and description to an embedding model (like OpenAI `text-embedding-ada-002`) to generate a vector array.
8. **Vector Database Querying:** Store the vectors in a vector database (like Pinecone, or PostgreSQL with `pgvector`).
9. **Natural Language Search API:** Accept a plain-english search query (e.g., "connect to redis"), generate its vector, and perform a cosine similarity search to find the closest code snippets.
10. **Standard Keyword Search:** Maintain standard full-text search as a fallback if the semantic search yields low-confidence results.
11. **Search Highlighting:** Highlight the specific lines of code or tags that caused the snippet to appear in the search results.

#### Organization & Discovery
12. **Favorites & Bookmarks:** Users can click a star icon to save snippets to their personal "Favorites" folder.
13. **Trending Snippets:** A dashboard showing the most copied or most viewed snippets in the company over the last 30 days.
14. **Folder Hierarchy:** Allow users to organize their private snippets into nested folders.
15. **Tagging System:** MaterialUI Chips to categorize snippets; clicking a tag filters the global feed.

#### Collaboration & Quality Control
16. **Comments System:** Threaded comments below a snippet where developers can ask questions or suggest optimizations.
17. **Upvote/Downvote System:** StackOverflow-style voting to ensure the most efficient, bug-free snippets rise to the top of search results.
18. **Deprecation Flag:** A button allowing a senior developer to mark an old snippet as "Deprecated" (putting a red banner on it) so juniors know not to use it in new code.
19. **Forking:** Allow a user to duplicate a team snippet into their personal workspace to modify it without affecting the original.

#### Developer Experience & Integrations
20. **VS Code Extension API:** Design the backend REST APIs to easily support a future VS Code extension, allowing developers to search the platform directly from their IDE.
21. **cURL Generator:** Provide a pre-formatted `curl` command to fetch the raw text of the snippet via API for use in bash scripts.
22. **Dark Mode:** Mandatory dark theme for the entire application, prioritizing contrast for the code blocks.
23. **Markdown Rendering:** Support rendering markdown in the snippet's description field for detailed usage instructions.

#### Security & Architecture
24. **Role-Based Access Control:** Spring Security ensuring snippets marked "Private" cannot be seen or searched by other users.
25. **Secret Scanning:** A backend security check that runs before saving a snippet. If it detects an AWS Key or API token in the raw code, it immediately blocks the save and throws a warning to the user.
