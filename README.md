#Hi, I'm Ananya 👋

Security engineering student at CMR College of Engineering & Technology, Hyderabad. I work at the intersection of application security and AI, and I'm looking for security engineering or AI/LLM security roles.

Experience: Information Security Associate Intern, Telangana Cyber Security Bureau (Jan–Mar 2026). Triaged live security events with Google SecOps and SentinelOne.

Projects
🛡️ BreachMap: secure code review

Code review tool for PHP and Python web apps. Combines manual source analysis with Semgrep, Bandit, and PHPStan, maps findings to OWASP Top 10 (2021), scores them with CVSS v3.1, and suggests remediation.

Live demo: breach-map.vercel.app
Stack: TypeScript, Python, Semgrep, Bandit, PHPStan, Psalm
🤖 AI SOC Simulator: AI-assisted L1 alert triage

Simulates an AI agent triaging routine SOC alerts and escalating uncertain or high-risk cases to a human. Generates synthetic attack logs, detects four scenarios with rules mapped to MITRE ATT&CK, retrieves similar past incidents with ChromaDB, and scores confidence. Deterministic guardrails have the final say on the LLM's decisions. All response actions are simulated.

Stack: Python, FastAPI, ChromaDB, LangChain (Groq), React 18, TypeScript, Vite
Tests: pytest
Known limits: 5 synthetic incidents in the knowledge base, live LLM calls untested, in-memory state, no CI or Docker
🧠 AIVulnDB: CVE-style catalog for AI tool vulnerabilities (in development)

Planned catalog of vulnerabilities in AI tools, complementing NVD. Six categories: prompt injection, training data poisoning, MCP exploitation, plugin context leakage, indirect prompt injection, and model inversion. Site: aivulndb.quest

Skills
Security: SIEM, incident response, vulnerability assessment, OWASP Top 10, static analysis, MITRE ATT&CK
AI/LLM: prompt engineering, LLM red-teaming, embeddings, LangChain, Hugging Face, RAG
Dev: Python, FastAPI, React/TypeScript, Docker, Git, Linux
Currently

Building an AI chatbot hacking lab to learn LLM security by attacking it.

📫 anannyaa019@gmail.com · [LinkedIn](https://www.linkedin.com/in/ananyaa-k)
