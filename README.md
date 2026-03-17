🍽️ RAG-Based AI Chatbot for The Golden Bamboo Restaurant

An AI-powered chatbot built with n8n and Gemini API to provide automated customer support and intelligent responses for The Golden Bamboo Restaurant.

✨ Features

Automated responses to customer queries

AI-powered chatbot using RAG (Retrieval-Augmented Generation)

Workflow automation via n8n

Context-aware replies based on restaurant data

Real-time response system

Scalable for menu updates, reservations, and FAQs

🏗️ Architecture Overview

User Query – Customer asks a question (website, WhatsApp, or Messenger)

n8n Workflow – Captures the query and triggers automation

Retrieval Layer – Searches restaurant knowledge base (menu, hours, etc.)

AI Processing – Query + retrieved data sent to AI model (Gemini/OpenAI)

Response Generation – AI generates accurate and natural reply

Response Delivery – Answer is sent back to the user

Optional Logging – Store conversations for analytics and improvement

⚙️ Installation & Setup

Clone the repository:

git clone(https://github.com/Jummoshuvo/RAG-workflow-for-The-Golden-Bamboo-Restaurant.git)
