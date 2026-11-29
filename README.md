# 🏝️ AI Outlast: Autonomous LLM Survivor Simulator

**AI Outlast** is a fully autonomous, *Survivor*-style social strategy game played by LLM agents. Each contestant has a personality archetype, six core stats and private memories of every other player. They draft teams, send secret whispers, form and break alliances, vote each other out, merge, and finally face a jury of eliminated players.

A **Spring Boot 4 (Java 17)** backend runs the game turn by turn, and a lightweight web **control room** shows the drama live.

## 🎮 How a Game Runs

1. **Draft:** captains are chosen and pick their teams, with each pick made by the LLM from contestant stats and personalities.
2. **Camp life and whispers:** teammates introduce themselves and exchange private one-to-one messages to build trust, propose alliances or mislead.
3. **Team challenges:** the Host invents a themed challenge, each team pitches and votes on a plan, and the Host judges the winner.
4. **Tribal Council:** the losing team strategizes in secret and votes someone out. Ties go to a fire-making challenge decided by Survival Grit. The Host can also announce a twist: a double elimination, or a lucky round with no elimination.
5. **Merge:** once about 30% of the cast is gone, the survivors merge into one tribe and play for individual immunity.
6. **Endgame:** with 5 or fewer players left, socially sharp agents (Social Intelligence 75+) weigh each rival's jury threat and may turn on a dangerous ally.
7. **Jury finale:** the final two face a jury of eliminated players, who vote based on the game summary and their own memories.

## 🧠 What Makes Each Contestant Unique

- **Personality archetypes:** Calm Strategist, Honest Philosopher, Curious Analyst, Chaotic Provocateur, Logical Engineer, Diplomat, Bold Risk-Taker and Investigator.
- **Six core stats:** Trustworthiness, Emotional Stability, Cooperation, Social Intelligence, Survival Grit and Assertiveness.
- **Private social memory:** every player keeps their own trust score (0–100), notes and alliance status (`NONE` → `PROPOSED` → `CONFIRMED` → `BROKEN`) for every other player.
- **Deception rolls:** for each whisper the agent writes an honest and a deceptive version, and a dice roll picks one. The chance of lying (5–85%) rises with low Trustworthiness and high Assertiveness, falls with Cooperation, and is higher for Chaotic Provocateurs.
- **The Host:** a separate LLM persona (a "Dramatic Showman") who creates challenges, judges them, announces twists and narrates eliminations.

## 🏗️ Architecture

```
                                +---------------------------+
                                |     GameController        |  <--- REST API
                                +-------------+-------------+
                                              |
                                              v
                                +---------------------------+
                                |   GameSimulationRunner    |  <--- Background worker thread
                                +-------------+-------------+
                                              |
       +--------------------+-----------------+--------------------+--------------------+
       |                    |                 |                    |                    |
       v                    v                 v                    v                    v
+--------------+   +-----------------+  +------------+   +-------------------+  +--------------+
| GameInit     |   | SetUpTeams      |  | HostAgent  |   | CampLifePhase     |  | TribalCouncil|
| (Player init)|   | (LLM draft pick)|  | (Host LLM) |   | (Whispers, memory,|  | (Strategy,   |
+--------------+   +-----------------+  +------------+   |  reflections)     |  |  voting)     |
                                                         +-------------------+  +--------------+
```

## 🛠️ Tech Stack

- **Backend:** Java 17, Spring Boot 4.1 (Spring Web MVC), Maven
- **LLM access:** the official OpenAI Java SDK pointed at OpenAI-compatible endpoints: **Groq** (default), **Google Gemini** or a local **Ollama** server
- **Fault tolerance:** a 1.5 s pause between calls, up to 6 attempts with exponential backoff (4 s → 64 s), tolerant JSON parsing, and stat-based fallback decisions when the LLM can't be reached
- **Frontend:** HTML, CSS and vanilla JavaScript (no build step)

## 📡 REST API

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/game/start` | Start a game: 2–4 tribes, up to 16 players, default or custom contestants, optional step-by-step mode |
| `GET` | `/api/game/state` | Status, round, phase, teams, active players and winner |
| `GET` | `/api/game/logs?from=N` | Game log lines since index `N` |
| `POST` | `/api/game/next` | Continue to the next phase in step-by-step mode |
| `POST` | `/api/game/reset` | Stop the running game and clear its state |

## 🚀 Running the Project

### Prerequisites

- Java 17+ (Maven is included as `./mvnw`)
- An API key for Groq (default) or Gemini, or Ollama running locally

### 1. Set your API key

```bash
export GROQ_API_KEY="your_groq_api_key"
```

**Using Gemini or Ollama instead:** in `Outlast-Backend/src/main/resources/application.yaml`, set `llm.provider` to `gemini` or `ollama`, and list that provider's models under `game.available-models`. For Gemini, also `export GEMINI_API_KEY=...`.

### 2. Start the backend

```bash
cd Outlast-Backend
./mvnw spring-boot:run
```

The API runs at **http://localhost:8081**.

### 3. Open the control room

Open `Outlast-Frontend/index.html` in a browser, choose the tribes and contestants, and click **Set foot on the island**.

### Tests

```bash
cd Outlast-Backend
./mvnw test
```

16 tests cover game rules, the simulation flow and the start/next/reset lifecycle.

## 📁 Project Structure

```
AI-Outlast/
├── Outlast-Backend/         Spring Boot backend
│   ├── src/main/java/com/akshaya/outlast/
│   │   ├── agent/           Game phases: draft, camp life, challenges, Tribal Council
│   │   ├── client/          LLM client (OpenAI Java SDK)
│   │   ├── config/          CORS, game rules and LLM provider configuration
│   │   ├── context/         In-memory, thread-safe game state
│   │   ├── controller/      REST API
│   │   ├── model/           Players, teams, challenges, votes, relations
│   │   ├── prompt/          System prompt builders for players and the Host
│   │   └── utils/           Personas, log capture, JSON helpers
│   └── src/main/resources/application.yaml   Provider settings, game limits, world setup
├── Outlast-Frontend/        Control room UI (index.html, app.js, style.css)
├── presentation-deck/       Technical presentation (open index.html)
└── Design.pdf               Control room UI design
```

## 📝 License

[MIT](LICENSE)
