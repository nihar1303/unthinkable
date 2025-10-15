AI Customer Support Bot for Unthinkable.co
This project is a sophisticated, single-file web application that simulates an AI-powered customer support chatbot for a digital product engineering company, Unthinkable.co. It features a professional landing page and a fully interactive chat interface powered by Google's Gemini API.

🚀 Objective
The primary goal is to simulate realistic customer support interactions, handling frequently asked questions (FAQs) with predefined answers and leveraging a Large Language Model (LLM) for more complex queries. The application is designed to manage conversation context, simulate escalation to a human agent, and provide summaries of the session, fulfilling all the core requirements of a modern AI support bot.

✨ Features
The application is built with a two-view architecture as detailed in the project's wireframe: a landing page and a chat view.

Landing Page (LandingPageView)

Hero Section: A welcoming introduction with a "Start Chat" call-to-action.

Capabilities Section: Highlights key features like 24/7 support and technical assistance.

FAQ Section: An interactive accordion that provides answers to common questions.

Fully Responsive: Designed to look great on all devices, from desktops to mobile phones.

Chat Interface (ChatView)

Real-time Conversation: Users can ask questions and receive instant responses.

Contextual Memory: The chatbot remembers previous parts of the conversation to provide relevant answers.

FAQ-Grounded Responses: For common questions, the bot provides instant, predefined answers for speed and accuracy.

LLM Integration: For questions not covered in the FAQs, the bot securely sends the query and conversation context to the Gemini API to generate an intelligent response.

Escalation Simulation: If a user's query cannot be resolved or they express frustration, the chatbot will automatically escalate the conversation and lock the input field, simulating a handoff to a human agent.

Dynamic Session Summarization: The AI periodically generates a concise, one-sentence summary of the conversation.

🛠️ Technical Stack
Frontend: HTML5, Tailwind CSS, and vanilla JavaScript (ES6).

AI & LLM: Google Gemini API (gemini-2.5-flash-preview-05-20) for natural language understanding, response generation, and summarization.

⚙️ Setup and Usage
Because the entire application is self-contained in a single file, setup is simple.

Download the index.html file.

Get a Google Gemini API Key:

Visit Google AI Studio.

Click on "Get API key" and create a new key.

Add the API Key to the file:

Open index.html in a text editor.

Find the line const API_KEY = ""; (around line 290).

Paste your API key between the quotes.

Run the Application:

Save the file and open index.html in any modern web browser (like Chrome, Firefox, or Safari).

🧠 Prompt Engineering
The chatbot's intelligence is guided by a carefully structured set of prompts sent to the Gemini API.

System Prompt (The AI's Core Rules)
This prompt defines the AI's persona, its knowledge boundaries, and its critical instructions. It ensures the AI remains helpful, on-brand, and safe.

You are an AI assistant for 'Unthinkable', a digital product engineering company. Your goal is to answer customer questions based *only* on the provided FAQ data. Be friendly and professional. Do not invent information. If the user's question cannot be answered from the FAQ, or if they express frustration or ask to speak to a human, you MUST escalate. To escalate, your entire response must be the exact phrase: 'ESCALATE: I understand. Let me connect you with a specialist who can provide more detailed information.'

Dynamic User Prompt (Turn-by-Turn Context)
This prompt is built for every message the user sends. It provides the AI with all the context needed to answer the current question accurately.

It is structured as follows:

FAQ Data: The complete set of approved questions and answers is injected.

Conversation History: The previous turns of the conversation are included to give the AI "memory."

Current User Query: The user's most recent message.

This structure allows the AI to check the FAQs first before using its more general knowledge, ensuring consistency and accuracy.