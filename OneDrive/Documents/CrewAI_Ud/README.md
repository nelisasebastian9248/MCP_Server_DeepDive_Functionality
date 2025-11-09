🧠 CrewAI Debate Crew

A multi-agent AI project built using CrewAI, where two autonomous agents — a Debater and a Judge — engage in a structured debate on a given topic. The Debater takes positions for and against an argument, while the Judge evaluates the reasoning and delivers a final verdict.

This project was designed to explore CrewAI’s orchestration capabilities, multi-agent reasoning, and how large language models (LLMs) can emulate rational discourse.

⚙️ Tech Stack

CrewAI — Agent orchestration and task management

uv — Fast Python environment & dependency manager

Python 3.10+

OpenAI / Anthropic / Gemini API (configurable as LLM backends)

🚀 Project Overview
🧩 Crew Structure
Role	Description
🗣️ Debater (Pro)	Argues in favor of the topic, presenting logical and persuasive points.
🧠 Debater (Con)	Opposes the topic with counterpoints and rebuttals.
⚖️ Judge	Evaluates both sides’ reasoning, coherence, and persuasiveness, and declares a winner.
🧾 Tasks

Task	Description
Propose	The “Pro” debater opens the discussion with an argument supporting the topic.
Oppose	The “Con” debater challenges the initial claim, presenting counterarguments.
Decide	The “Judge” analyzes both positions and provides a final verdict summarizing key points.