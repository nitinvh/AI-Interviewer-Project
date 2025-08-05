# AI Interviewer: Automated Interview Practice with AutoGen (POC)
This project presents an AI Interviewer, a sophisticated system designed to help users practice job interviews. Leveraging the AutoGen framework, it creates a dynamic and interactive interview experience where an Interviewer agent and an Interviewer Coach agent collaboratively assess and guide the user, providing immediate feedback and improving interview skills.

## Project Description
Preparing for job interviews can be challenging, often lacking realistic practice and constructive feedback. The AI Interviewer aims to fill this gap by providing an automated, intelligent platform for interview simulation. Users can engage in mock interviews, receive real-time coaching, and get actionable insights to refine their responses and presentation.

## This system is built to:

Simulate Realistic Interviews: Engage users in a conversational interview flow.

Provide Constructive Coaching: Offer guidance and feedback on interview performance.

Facilitate Collaborative Assessment: Allow AI agents to work together to evaluate responses.

Utilize Advanced LLMs: Power the interview and coaching logic with a capable large language model.

Offer a Flexible Interface: Interact with the user through a User Proxy Agent.

## Architecture and Workflow
The AI Interviewer operates through a collaborative multi-agent setup orchestrated by AutoGen, specifically using a RoundRobinGroupChat for interaction between the core agents and the user proxy.


## Agent Roles and Responsibilities:
### User Proxy Agent:

Role: The primary interface between the human user (interviewee) and the AI agents.

#### Responsibilities:

Receives the user's responses to interview questions.

Forwards these responses to the Interviewer Agent or Interviewer Coach Agent within the RoundRobinGroupChat.

Displays the interview questions and coaching feedback from the AI agents back to the user.

Facilitates the overall conversational flow.

### Interviewer Agent:

Role: Conducts the mock interview by asking relevant questions.

#### Responsibilities:

Initiates the interview process.

Asks interview questions based on a predefined or dynamic interview script/topic.

Evaluates the user's responses and determines the next question or if coaching is needed.

Communicates with the Interviewer Coach Agent for collaborative assessment and feedback generation.

### Interviewer Coach Agent:

Role: Provides constructive feedback and guidance to the user.

#### Responsibilities:

Observes the user's responses (potentially through the Interviewer Agent).

Analyzes the strengths and weaknesses of the user's answers.

Generates actionable coaching tips and suggestions for improvement.

Communicates feedback either directly to the user (via User Proxy) or to the Interviewer Agent for integrated feedback.

## Collaborative Flow (RoundRobinGroupChat):
The Interviewer, Interviewer Coach, and User Proxy agents are participants in a RoundRobinGroupChat. This means they take turns communicating.

The User Proxy passes the user's answer.

The Interviewer asks a question or evaluates.

The Interviewer Coach provides feedback or suggestions.

This round-robin dynamic ensures a collaborative and iterative interview and coaching process.

## Technologies Used
Python: The core programming language for the entire system.

AutoGen: The powerful framework used for building and orchestrating the multi-agent conversations and the RoundRobinGroupChat.

Google Gemini API: The Large Language Model (LLM) powering the intelligence of all agents. It is accessed via AutoGen's OpenAIChatCompletionClient, which is configured to communicate with the Gemini API.

python-dotenv: For securely managing API keys and environment variables.

