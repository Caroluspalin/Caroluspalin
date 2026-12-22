# Hi, I'm Carolus Palin

IT student at Haaga-Helia in Helsinki. I build backends and small LLM applications, and I care about how to check that they work: tests, evals, and clear limits on what the model may decide.

**Looking for a software development or AI internship, starting January 2027.**

[LinkedIn](https://www.linkedin.com/in/caroluspalin) · [caroluspalin@icloud.com](mailto:caroluspalin@icloud.com) · [palinweb.fi](https://palinweb.fi)

## Try them live

- **[SQL Treeni](https://caroluspalin.github.io/sql-playground/)**: 30 SQL exercises that run entirely in the browser
- **[Golftracker](https://golftracker-8j9l.onrender.com)**: log in with `demo` / `demo1234`. It runs on a free server, so the first load can take a minute or two.

## Projects

<table>
<tr>
<td width="230" valign="top">
<a href="https://github.com/Caroluspalin/caddie"><img src="https://raw.githubusercontent.com/Caroluspalin/caddie/main/docs/demo.gif" width="215" alt="Caddie: a golf shot is described in Finnish and the app recommends a club"></a>
</td>
<td valign="top">

### [Caddie](https://github.com/Caroluspalin/caddie)

A golf caddie for the phone. You describe the shot in your own words, and it picks a club and explains why.

The language model only reads the sentence and words the explanation. The club and the distances are calculated in plain Python, and code checks the model's text before it is shown. The README lists what those checks still miss.

`Python` `FastAPI` `OpenAI API` `SQLite` · 268 tests

### [grocery-agent](https://github.com/Caroluspalin/grocery-agent)

An AI agent that builds a grocery list for a diet and a budget. The agent loop is custom, with no framework, and prices and sums come from tools, not from the model.

Measured with 25 eval cases: gpt-4.1-mini passes 76 % on average. A newer model scored 79 %, which is within run-to-run variation, and used three times as many input tokens.

`Python` `OpenAI API` `SQLite` · 126 tests

</td>
</tr>
</table>

| Project | What it is | Built with |
|---|---|---|
| **[Golftracker](https://github.com/Caroluspalin/GolfTracker)** | Golf round tracker with accounts and roles. The server checks that you can only edit your own rounds. | Java, Spring Boot, PostgreSQL, Docker |
| **[Lead-Generator](https://github.com/Caroluspalin/Lead-Generator)** | Finds local businesses with a missing or broken website, scores them and generates a demo site for each. My largest project. | React, TypeScript, FastAPI, Supabase, Cloudflare |
| **[sql-playground](https://github.com/Caroluspalin/sql-playground)** | The SQL exercises above. SQLite runs in the browser, so there is no backend. | React, TypeScript, WebAssembly |

## How I work

I build with AI coding tools, mainly Claude Code. I set the goal and the limits, and use tests and evals to decide whether a change goes in. Caddie's [prompt log](https://github.com/Caroluspalin/caddie/blob/main/PROMPTLOG.md) (in Finnish) shows the prompts and what went wrong.

**Languages:** Python, TypeScript, Java, SQL  
**Backend and data:** FastAPI, Spring Boot, PostgreSQL, SQLite, Supabase  
**Frontend:** React, Next.js, Tailwind  
**LLM:** OpenAI API, tool calling, structured output, evals, RAG with LangChain and ChromaDB  
**Delivery:** GitHub Actions, Docker, Cloudflare
