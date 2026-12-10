# Software Requirements Specification (SRS)
## Project 19: Course Roadmap Generator (Goal-Driven AI)

### 1. Project Description
An educational platform that creates highly customized, step-by-step learning roadmaps. Instead of browsing a static catalog, a user inputs their end goal (e.g., "I want to become a Full-Stack React/Spring Developer") and their current skill level. The AI generates a visual, node-based flowchart of courses, articles, and projects required to achieve that specific goal.

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, React-Flow (for rendering node-based roadmaps).
- **Backend:** Java Spring Boot (Graph data structures, AI prompt engineering, REST APIs).
- **Scope:** Dynamic graph generation, goal-parsing logic, progress tracking across complex trees.

### 3. Functionalities (Minimum 25)

#### Roadmap Generation (Backend)
1. **Goal Parsing API:** An endpoint that accepts a user's natural language goal and current knowledge state.
2. **AI Prompt Orchestration:** Spring Boot calls an external LLM (like OpenAI) with a strict prompt to return a JSON array of sequential learning steps.
3. **Graph Data Construction:** Convert the AI's JSON output into a directed acyclic graph (DAG) structure, defining prerequisites (Node A must be completed before Node B).
4. **Content Matching:** The backend cross-references the AI's suggested steps against the platform's internal database to attach real course links to the roadmap nodes.
5. **Difficulty Scaling:** Adjust the length and depth of the generated roadmap based on whether the user selected "Beginner", "Intermediate", or "Advanced".

#### Visual Roadmap Interface (React)
6. **Interactive Node UI:** Utilize `React-Flow` to render the roadmap as a beautiful, interactive flowchart.
7. **Node Details Drawer:** Clicking a node slides out a MaterialUI Drawer showing the syllabus, estimated hours, and course links for that specific step.
8. **Progress Checkmarks:** Users can check off a node, causing it to turn green and "unlocking" the connected subsequent nodes.
9. **Zoom & Pan Controls:** Allow users to navigate massive, multi-year learning roadmaps easily.
10. **Alternative Paths:** Visual forks in the road (e.g., "Choose Path A: MySQL or Path B: MongoDB") where the user's choice collapses the unchosen path.

#### Customization & Tracking
11. **Edit Roadmap:** Allow users to manually delete a node they already know or inject a custom node into the graph.
12. **Time Estimator:** Aggregate the hours of all incomplete nodes to show an "Estimated Time to Goal" metric.
13. **Weekly Milestones:** Break the massive roadmap down into a "Tasks for this week" to-do list to prevent overwhelm.
14. **Roadmap Forking:** Allow users to browse public roadmaps created by others and "Fork" them to their own account.
15. **Save to PDF:** Export the visual flowchart as a high-resolution PDF or image file.

#### Social & Community
16. **Public Roadmap Gallery:** A dashboard of the most popular community-generated roadmaps (e.g., "The Ultimate DevOps Guide").
17. **Upvoting System:** Users can upvote public roadmaps they found helpful.
18. **Creator Profiles:** Users who generate highly upvoted roadmaps get a "Top Guide" badge on their profile.
19. **Comment Threads:** A discussion section attached to public roadmaps for users to ask questions about specific steps.

#### Backend Administration & Security
20. **Graph Persistence:** Store the complex DAG structures efficiently in a relational database using adjacency lists or closure tables via Spring Data JPA.
21. **User Authentication:** Spring Security JWT to save personal progress.
22. **Content Fallbacks:** If the AI suggests a topic the platform doesn't have a course for, automatically append a YouTube search link for that topic.
23. **API Rate Limiting:** Prevent users from spamming the "Generate Roadmap" button, as LLM API calls are expensive.
24. **Caching Public Roadmaps:** Use Redis to cache the JSON structure of popular public roadmaps to ensure instant loading.
25. **Admin Content Manager:** UI for admins to update the underlying database of courses that the AI pulls from.
