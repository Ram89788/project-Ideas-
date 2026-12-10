# Software Requirements Specification (SRS)
## Project 13: Emotion-Aware Chatbot with Response Tuning

### 1. Project Description
A customer service or mental wellness chatbot that actively listens to the emotional undertone of the user's messages. By utilizing sentiment analysis, the bot detects if a user is angry, anxious, or happy, and dynamically adjusts the tone, pacing, and vocabulary of its responses (e.g., becoming more apologetic and escalating to a human faster if the user is furious).

### 2. Core Scope & Tech Stack
- **Frontend:** ReactJS (Vite), TailwindCSS, MaterialUI (Chat interface, emotion indicators).
- **Backend:** Java Spring Boot (NLP integration, state management, routing).
- **Scope:** Sentiment analysis integration, stateful conversational flows, real-time messaging.

### 3. Functionalities (Minimum 25)

#### Frontend (React + MaterialUI)
1. **Interactive Chat UI:** A modern, mobile-friendly chat window with message bubbles (user on right, bot on left).
2. **Typing Indicators:** Animated "Bot is typing..." dots to simulate human pacing.
3. **Emotion Visualizer (Optional UI):** A small emoji or color indicator subtly glowing around the chat border reflecting the currently detected mood of the conversation.
4. **Quick Reply Buttons:** Suggest 3-4 predefined responses at the bottom of the screen to speed up the conversation.
5. **Feedback Toggles:** Thumbs up/down buttons on the bot's responses to gather training data.
6. **Chat History Viewer:** Ability for the user to scroll up and view past conversation history.
7. **Human Handoff Alert:** A clear visual change when the bot transfers the chat to a live human agent.
8. **Dark/Light Mode:** Customizable themes for the chat widget.

#### Backend (Spring Boot Core Features)
9. **WebSocket Communication:** Use Spring WebSockets (STOMP) for low-latency, bi-directional real-time chat.
10. **NLP API Integration:** Send user messages to a sentiment analysis API (e.g., Google Cloud NLP, IBM Watson, or a local Python ML microservice).
11. **Emotion Scoring Engine:** Parse the NLP response to categorize the user's emotion into vectors (e.g., Anger: 0.8, Sadness: 0.2).
12. **Response Tuning Logic:** A Java service that holds multiple templates for the same intent. (e.g., If Intent=Refund & Emotion=Angry -> Use Apologetic Template. If Emotion=Neutral -> Use Standard Template).
13. **Session Management:** Store conversation context (e.g., order numbers mentioned) in Redis or a Spring Session to maintain continuity across messages.
14. **Human Escalation Trigger:** If the "Anger" score exceeds a specific threshold for two consecutive messages, automatically route the chat to the human agent queue.

#### Admin & Agent Features
15. **Live Agent Dashboard:** A separate React route for human agents to monitor active bot conversations.
16. **Agent Takeover:** A button for a human agent to instantly interrupt the bot and take control of a specific chat session.
17. **Transcript Storage:** Save completed chat transcripts in a relational database using Spring Data JPA.
18. **Emotion Analytics Dashboard:** Charts showing the average customer sentiment at the beginning of a chat versus the end of a chat.

#### Advanced Conversational Capabilities
19. **Fallback Intent Handling:** A graceful error message ("I'm sorry, I don't quite understand...") if the user asks something completely out of scope.
20. **Profanity Filter:** Automatically censor offensive words and immediately warn the user or escalate the chat.
21. **Delay Emulation:** Introduce a slight artificial delay (e.g., 1-2 seconds) before the bot replies to make it feel less robotic.
22. **Multi-Language Support:** Detect the user's language and respond using translated templates.

#### Security & Configuration
23. **Data Anonymization:** Backend logic that scrubs credit card numbers or Social Security Numbers from the text before saving the transcript to the database.
24. **JWT Authentication (Agents):** Secure the agent dashboard so only authorized staff can read transcripts.
25. **Customizable Thresholds:** An admin settings page to adjust exactly what sentiment score triggers a human escalation, without touching the code.
