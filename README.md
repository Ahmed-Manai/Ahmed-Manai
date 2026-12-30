<h1 align="center">Hi, I'm Ahmed Manai 👋</h1>

<p align="center">
  <b>Full-Stack &amp; AI Engineer · Microsoft Certified Azure Solutions Architect Expert</b><br/>
  LLM apps · RAG · AI agents · .NET · Angular · Spring Boot · Azure
</p>

<p align="center">
  <a href="mailto:manai.ahmed.tn@gmail.com"><img src="https://img.shields.io/badge/Email-manai.ahmed.tn%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://img.shields.io/badge/Location-Tunis%2C%20Tunisia-0A66C2?style=flat&logo=googlemaps&logoColor=white" alt="Location"/>
  <a href="https://github.com/Ahmed-Manai?tab=repositories"><img src="https://img.shields.io/badge/Repositories-browse-181717?style=flat&logo=github&logoColor=white" alt="Repositories"/></a>
</p>

---

## About me

I build cloud-native applications end to end, from Angular front ends to .NET and Spring Boot services on Azure, and more and more the AI features inside them: LLM integrations, retrieval-augmented generation (RAG) and semantic search. I have 3+ years of professional experience and hold the **Microsoft Certified: Azure Solutions Architect Expert** certification.

- 🤖 I build LLM features with Azure OpenAI and the OpenAI API: embeddings, vector search and RAG
- 🧩 I contribute to [Quarkus LangChain4j](https://github.com/quarkiverse/quarkus-langchain4j), the Java framework for LLM apps and agents: I work on its Azure OpenAI extension, where my [v1 endpoints support](https://github.com/quarkiverse/quarkus-langchain4j/pull/3100), [Responses API support](https://github.com/quarkiverse/quarkus-langchain4j/pull/3292) and two streaming chat model fixes ([#3299](https://github.com/quarkiverse/quarkus-langchain4j/pull/3299), [#3305](https://github.com/quarkiverse/quarkus-langchain4j/pull/3305)) are merged, and I track what is still missing in [#3293](https://github.com/quarkiverse/quarkus-langchain4j/issues/3293)
- 🧠 I build tools for AI agents with the Model Context Protocol (MCP): my [docs-rag-mcp](https://github.com/Ahmed-Manai/docs-rag-mcp) server is on NuGet and in the official MCP Registry, and I fix bugs in the [MCP C# SDK](https://github.com/modelcontextprotocol/csharp-sdk/pull/2041) it is built on
- 🔗 I contribute fixes to [LangChain4j](https://github.com/langchain4j/langchain4j/pulls?q=is%3Apr+author%3AAhmed-Manai) (tool calling, chat memory) and [Keycloak](https://github.com/keycloak/keycloak/pulls?q=is%3Apr+author%3AAhmed-Manai) (admin console, where my [html lang fix](https://github.com/keycloak/keycloak/pull/55491) is merged)
- 🏗️ I design cloud systems on Azure (Functions, AKS, Service Bus, Cosmos DB) with a focus on performance and cost
- ⚡ I work on real-time data processing with gRPC, SignalR, MQTT and ZeroMQ
- ✍️ I write about LLMs, RAG and search: [I built a local RAG server for Claude and Copilot in C#. Here is what I learned about search.](https://dev.to/ahmed_manai/i-built-a-local-rag-server-for-claude-and-copilot-in-c-here-is-what-i-learned-about-search-2h3), [I added a reranker to my local RAG server](https://dev.to/ahmed_manai/i-added-a-reranker-to-my-local-rag-server-the-right-page-now-comes-first-for-18-of-22-questions-6g2), [Three things commenters asked me to measure](https://dev.to/ahmed_manai/three-things-commenters-asked-me-to-measure-in-my-local-rag-server-and-what-the-numbers-said-56ih), [I tested my RAG search on questions developers actually asked](https://dev.to/ahmed_manai/i-tested-my-rag-search-on-questions-developers-actually-asked-the-rerankers-gain-shrank-from-7-30p9) and [Four lines of aliases fixed what neither a reranker nor an LLM rewrite could](https://dev.to/ahmed_manai/four-lines-of-aliases-fixed-what-neither-a-reranker-nor-an-llm-rewrite-could-1o9h) on DEV, and [llm-articles](https://github.com/Ahmed-Manai/llm-articles)

## 🤖 AI & LLM work

| Project | What it is | Stack |
|---------|-----------|-------|
| [**docs-rag-mcp**](https://github.com/Ahmed-Manai/docs-rag-mcp) | An MCP server that lets Claude, GitHub Copilot and Cursor search your own Markdown, reStructuredText, AsciiDoc, Org mode, text, HTML, Word, OpenDocument Text, EPUB, PowerPoint, Jupyter notebooks and PDF files with RAG. Hybrid search (vectors + keywords), watched folders that stay in sync, and fully local with Ollama, or OpenAI or Azure OpenAI. Published on [NuGet](https://www.nuget.org/packages/DocsRagMcp) and in the official MCP Registry | C# · .NET 10 · MCP · SQLite |
| [**llm-articles**](https://github.com/Ahmed-Manai/llm-articles) | A practical guide to embeddings, cosine similarity, dense vector search and RAG, with runnable notebooks | Python · OpenAI |
| [**Azure OpenAI v1 endpoints for Quarkus LangChain4j**](https://github.com/quarkiverse/quarkus-langchain4j/pull/3100) | Adds support for the new Azure OpenAI `v1` API to the chat and embedding models. Merged | Java · Quarkus · LangChain4j |
| [**E-Learn-Transformers**](https://github.com/Ahmed-Manai/E-Learn-Transformers) | An Angular app that sends prompts to a GPT model and shows the generated text | Angular · TypeScript · OpenAI |

## 🚀 Latest releases

### [docs-rag-mcp](https://github.com/Ahmed-Manai/docs-rag-mcp)

<a href="https://www.nuget.org/packages/DocsRagMcp"><img src="https://img.shields.io/nuget/v/DocsRagMcp?logo=nuget&label=NuGet" alt="NuGet version"/></a>
<a href="https://github.com/Ahmed-Manai/docs-rag-mcp/actions/workflows/ci.yml"><img src="https://github.com/Ahmed-Manai/docs-rag-mcp/actions/workflows/ci.yml/badge.svg" alt="CI"/></a>
<a href="https://github.com/Ahmed-Manai/docs-rag-mcp/stargazers"><img src="https://img.shields.io/github/stars/Ahmed-Manai/docs-rag-mcp?style=flat&logo=github" alt="GitHub stars"/></a>

An MCP server that gives AI assistants retrieval-augmented generation over your own documents. Point it at a folder of notes, docs or PDFs and ask Claude, Copilot or Cursor questions about them: it answers from the most relevant passages and cites the file and section. Documents can stay on your machine with Ollama, and the index is a single SQLite file.

- **Hybrid search**: vector similarity blended with SQLite FTS5 keyword ranking, tuned on an evaluation set
- **Watch mode**: indexed folders stay in sync on their own, including changes made while the server was stopped
- **Incremental**: content hashes mean only changed files are embedded again
- **MCP resources**: indexed files are exposed as MCP resources, so the assistant can open the whole file behind an answer (0.7.0)
- **Reranking**: an optional cross-encoder reorders the best passages; on the SDK docs test set the right page comes first for 18 of 22 questions instead of 12 ([write-up](https://dev.to/ahmed_manai/i-added-a-reranker-to-my-local-rag-server-the-right-page-now-comes-first-for-18-of-22-questions-6g2)) (0.8.0)
- **Measured, not assumed**: the evaluation checks whether the right page reaches the reranker (it does for all 22 questions) and whether a score cutoff can spot questions the docs don't answer (it can't) ([write-up](https://dev.to/ahmed_manai/three-things-commenters-asked-me-to-measure-in-my-local-rag-server-and-what-the-numbers-said-56ih)) (0.9.0)
- **Formats built by contributors**: OpenDocument Text (`.odt`, 0.10.0, with lists and tables kept readable in 0.13.0), EPUB books (0.15.0), Jupyter notebooks (0.17.0), and Org mode notes and PowerPoint tables and speaker notes (0.19.0) came from one community contributor, reStructuredText and AsciiDoc headings (0.15.0) from another, PowerPoint slides (0.16.0) from a third, and `list_sources` by folder and EPUB chapter names from the table of contents (0.20.0) from two more, and CSV and TSV tables and WebVTT and SubRip transcripts (0.23.0) from two new contributors, OpenDocument spreadsheets, MDX cleanup and YouTube captions (0.24.0) from two returning contributors and a ninth, and Rich Text Format, LaTeX, OpenDocument presentations, an `index_folder` dry run and PDF passages named after their section (0.25.0) from two returning contributors, and passages that keep a long paragraph's sentences whole (0.29.0) from a tenth, PDF pages named after their section under a running header (0.30.0) from an eleventh, a list of the files skipped by the 25 MB limit (0.31.0) from a twelfth, and underlined Markdown headings (0.31.1) PowerPoint line breaks (0.31.2) and one-line table rows (0.31.3) from a returning contributor; twelve people have contributed so far
- **Aliases**: a short file that maps the words people use to the words in your documents (`middleware = filters`). On 30 real developer questions, the right page comes first for 25 instead of 21 and is in the top 20 for all 30, more than a reranker or an LLM query rewrite achieved ([write-up](https://dev.to/ahmed_manai/four-lines-of-aliases-fixed-what-neither-a-reranker-nor-an-llm-rewrite-could-1o9h)) (0.11.0)
- **Gains checked against noise**: the evaluation reports bootstrap intervals, which showed the reranker's +2 on real questions was noise while the aliases' gain held ([write-up](https://dev.to/ahmed_manai/my-rerankers-2-was-noise-four-lines-of-aliases-werent-46lf)). Guard questions catch aliases that push down questions using the same word in another meaning, and indexing warns about aliases that can't match anything (0.12.0)
- **Measured before optimizing**: a benchmark showed two thirds of search time was reading embeddings back from SQLite, so instead of adding a vector index, the vectors now stay in memory: about 35 ms per search on 100,000 passages instead of 245 ms, with the same exact results (0.18.0, [measurements](https://github.com/Ahmed-Manai/docs-rag-mcp/issues/56))
- **Timed on real docs**: the 1,005 files of the .NET C# guide index in 39 minutes on 4 vCPUs with Ollama and no GPU, almost all of it the embedding model; after that, re-checking every file takes 0.2 s and a search 50 to 80 ms ([timings](https://github.com/Ahmed-Manai/docs-rag-mcp#design-notes)). Since 0.29.0, the passages of small files share embedding requests, so the guide takes 210 requests instead of at least 1,005, which counts with hosted APIs that limit requests per minute
- **PDF papers read cleanly**: words in tightly justified lines, as LaTeX sets them, are no longer run together, and pages are split between paragraphs; on 28 questions about three arXiv papers, the right page is in the top 3 for 24 instead of 20 (0.28.0). Letter-spaced headings with kerned letters stay whole too (0.29.1), after a reviewer tested the same rule on the PdfPig pull request. Since then, section names from bookmarks no longer rank answers higher, so 0.29.3 shows them in results and citations but leaves them out of the embeddings; the [measurements](https://github.com/Ahmed-Manai/docs-rag-mcp#pdf-section-names) show which change made them unnecessary
- **No silent gaps**: files with no text to search, such as scanned PDFs without OCR, are named when a folder is indexed instead of sitting in the index unfindable (0.14.0)

```bash
claude mcp add docs-rag -- dnx DocsRagMcp --yes
```

Listed in [Awesome-LLM-RAG](https://github.com/jxzhangjhu/Awesome-LLM-RAG) and in the [TensorBlock](https://github.com/TensorBlock/awesome-mcp-servers), [Sagargupta16](https://github.com/Sagargupta16/awesome-mcp-servers) and [mcpHQ](https://github.com/mcpHQ/awesome-mcp-servers) awesome MCP servers lists, in [awesome-mcp-list](https://github.com/MobinX/awesome-mcp-list), in the .NET list [DotNetGuide](https://github.com/YSGStudyHards/DotNetGuide/blob/main/docs/DotNet/DotNetProjectPicks.md), and in the [ToolIndex](https://toolindex.org/tools/docs-rag-mcp/) catalog of AI agent tools. Its good first issues are listed on [up-for-grabs.net](https://up-for-grabs.net/), for people looking for a first open-source contribution.

[NuGet](https://www.nuget.org/packages/DocsRagMcp) · [Source](https://github.com/Ahmed-Manai/docs-rag-mcp) · [How it works (article)](https://dev.to/ahmed_manai/i-built-a-local-rag-server-for-claude-and-copilot-in-c-here-is-what-i-learned-about-search-2h3) · [Good first issues](https://github.com/Ahmed-Manai/docs-rag-mcp/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

### [Company Highlighter](https://github.com/Ahmed-Manai/company-highlighter-browser-extension)

A browser extension (Chrome, Edge, Firefox) that highlights the companies from your own list on any web page, which makes job boards, LinkedIn and news much faster to scan. Your list stays in your browser. Open to contributions: two features in the latest version were built by contributors.

<a href="https://github.com/Ahmed-Manai/company-highlighter-browser-extension">
  <img src="https://raw.githubusercontent.com/Ahmed-Manai/company-highlighter-browser-extension/main/docs/screenshot-highlights.png" alt="Company Highlighter highlighting company names on a job board" width="720"/>
</a>

[Download the latest release](https://github.com/Ahmed-Manai/company-highlighter-browser-extension/releases/latest) · [Source](https://github.com/Ahmed-Manai/company-highlighter-browser-extension) · [Good first issues](https://github.com/Ahmed-Manai/company-highlighter-browser-extension/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

## 🙌 Want to contribute?

Eleven people have contributed to docs-rag-mcp so far, each starting from a good first issue. These are open, with the files to start from and how to test:

- [Split RTF files at their headings (#111)](https://github.com/Ahmed-Manai/docs-rag-mcp/issues/111)
- [Read SmartArt and chart text in PowerPoint files (#115)](https://github.com/Ahmed-Manai/docs-rag-mcp/issues/115)
- [Read footnotes and endnotes in Word files (#150)](https://github.com/Ahmed-Manai/docs-rag-mcp/issues/150)
- [Leave HTML comments out of Markdown passages (#168)](https://github.com/Ahmed-Manai/docs-rag-mcp/issues/168)
- [Keep Excel rows on one line when a cell has a line break (#173)](https://github.com/Ahmed-Manai/docs-rag-mcp/issues/173)

New ones are added as they get picked up. See [all good first issues](https://github.com/Ahmed-Manai/docs-rag-mcp/issues?q=is%3Aissue+label%3A%22good+first+issue%22).

## 🤝 Open-source contributions

| Project | Contribution | Status |
|---------|--------------|--------|
| [dotnet/maui](https://github.com/dotnet/maui) | [Fix misleading MA002 warning text about implicit package references (#39858)](https://github.com/dotnet/maui/pull/39858) | ✅ Merged |
| [microsoft/mcp](https://github.com/microsoft/mcp) | [Return the tool list for an unknown tool in single mode (#4236)](https://github.com/microsoft/mcp/pull/4236), a bug I found and reported in [#4235](https://github.com/microsoft/mcp/issues/4235) | 👍 Approved |
| [quarkiverse/quarkus-langchain4j](https://github.com/quarkiverse/quarkus-langchain4j) | [Apply the chat-model credentials and API version to the Azure OpenAI streaming chat model (#3299)](https://github.com/quarkiverse/quarkus-langchain4j/pull/3299), which also made streaming calls send the Azure AD token | ✅ Merged |
| [quarkiverse/quarkus-langchain4j](https://github.com/quarkiverse/quarkus-langchain4j) | [Add Responses API support to the Azure OpenAI chat models (#3292)](https://github.com/quarkiverse/quarkus-langchain4j/pull/3292) | ✅ Merged |
| [quarkiverse/quarkus-langchain4j](https://github.com/quarkiverse/quarkus-langchain4j) | [Add max-completion-tokens and stop to the Azure OpenAI chat models (#3300)](https://github.com/quarkiverse/quarkus-langchain4j/pull/3300), needed by the o-series reasoning models | ✅ Merged |
| [quarkiverse/quarkus-langchain4j](https://github.com/quarkiverse/quarkus-langchain4j) | [Send the configured seed from the Azure OpenAI streaming chat model (#3305)](https://github.com/quarkiverse/quarkus-langchain4j/pull/3305) | ✅ Merged |
| [quarkiverse/quarkus-langchain4j](https://github.com/quarkiverse/quarkus-langchain4j) | [Add gpt-image-1 options to the Azure OpenAI image model (#3306)](https://github.com/quarkiverse/quarkus-langchain4j/pull/3306) | 🔄 In review |
| [quarkiverse/quarkus-langchain4j](https://github.com/quarkiverse/quarkus-langchain4j) | [Add embedding-model.user to the Azure OpenAI embedding model (#3304)](https://github.com/quarkiverse/quarkus-langchain4j/pull/3304) | 👍 Approved |
| [Azure/azure-sdk-for-net](https://github.com/Azure/azure-sdk-for-net) | [Read the Retry-After value, not its name, in the Azure OpenAI retry policy (#65864)](https://github.com/Azure/azure-sdk-for-net/pull/65864) | 🔄 In review |
| [UglyToad/PdfPig](https://github.com/UglyToad/PdfPig) | [Find word spaces in tightly justified lines in ContentOrderTextExtractor (#1595)](https://github.com/UglyToad/PdfPig/pull/1595), so papers set with LaTeX no longer come out as run-together words | 🔄 In review |
| [awaescher/OllamaSharp](https://github.com/awaescher/OllamaSharp) | [Keep the format when Chat sends tool results back to the model (#411)](https://github.com/awaescher/OllamaSharp/pull/411) | 🔄 In review |
| [awaescher/OllamaSharp](https://github.com/awaescher/OllamaSharp) | [Return the appended tool calls and images from MessageBuilder (#412)](https://github.com/awaescher/OllamaSharp/pull/412) | 🔄 In review |
| [modelcontextprotocol/csharp-sdk](https://github.com/modelcontextprotocol/csharp-sdk) | [Bind true and false prompt arguments to bool parameters (#2041)](https://github.com/modelcontextprotocol/csharp-sdk/pull/2041), a bug I found and reported in [#2040](https://github.com/modelcontextprotocol/csharp-sdk/issues/2040) | 🔄 In review |
| [CommunityToolkit/Aspire](https://github.com/CommunityToolkit/Aspire) | [Update the default Ollama image to 0.40.21 (#2753)](https://github.com/CommunityToolkit/Aspire/pull/2753), so models made for newer Ollama versions can be pulled | ✅ Merged |
| [dotnet/machinelearning](https://github.com/dotnet/machinelearning) | [Fix NER predicted tags shifted one word to the right (#7990)](https://github.com/dotnet/machinelearning/pull/7990), a bug in ML.NET's TorchSharp named entity recognition | 🔄 In review |
| [dotnet/machinelearning](https://github.com/dotnet/machinelearning) | [Read indexMapping before returning it to the pool in EnglishRobertaTokenizer (#8073)](https://github.com/dotnet/machinelearning/pull/8073), the cause of a flaky tokenizer test that blocked CI | 🔄 In review |
| [dotnet/extensions](https://github.com/dotnet/extensions) | [Detect FLAC audio in the OpenAI speech-to-text client (#8075)](https://github.com/dotnet/extensions/pull/8075), so FLAC audio is uploaded for transcription as `audio.flac` instead of `audio.mp3` | 🔄 In review |
| [spring-projects/spring-ai](https://github.com/spring-projects/spring-ai) | [Stream the text of buffered tool-call chunks in OpenAiChatModel (#7549)](https://github.com/spring-projects/spring-ai/pull/7549), so text a model sends alongside a tool call reaches the caller once | 🔄 In review |
| [langchain4j/langchain4j](https://github.com/langchain4j/langchain4j) | [Count only responses with tool calls against maxToolCallingRoundTrips (#7273)](https://github.com/langchain4j/langchain4j/pull/7273) | 🔄 In review |
| [langchain4j/langchain4j](https://github.com/langchain4j/langchain4j) | [Compare the memory id with the default id by value in ChatMemoryService (#7272)](https://github.com/langchain4j/langchain4j/pull/7272) | 🔄 In review |
| [keycloak/keycloak](https://github.com/keycloak/keycloak) | [Set the admin console html lang attribute from the user locale (#55491)](https://github.com/keycloak/keycloak/pull/55491), a bug I found and reported in [#55490](https://github.com/keycloak/keycloak/issues/55490) | ✅ Merged |
| [keycloak/keycloak](https://github.com/keycloak/keycloak) | [Show an error when an uploaded JSON file is not valid (#55498)](https://github.com/keycloak/keycloak/pull/55498) | 🔄 In review |
| [quarkiverse/quarkus-langchain4j](https://github.com/quarkiverse/quarkus-langchain4j) | [Support Azure OpenAI v1 endpoints for chat and embedding models (#3100)](https://github.com/quarkiverse/quarkus-langchain4j/pull/3100) | ✅ Merged |

## Tech stack

<p>
  <img src="https://skillicons.dev/icons?i=cs,dotnet,java,spring,python,ts,js,angular,react,azure,docker,kubernetes,mysql,mongodb,postgres,git,githubactions&perline=9" alt="Tech stack"/>
</p>

| Area | Technologies |
|------|--------------|
| **AI & LLM** | Azure OpenAI, OpenAI API, Ollama, Model Context Protocol (MCP), Microsoft.Extensions.AI, LangChain4j, RAG, embeddings, vector search, prompt engineering |
| **Languages** | C#, Java, Python, TypeScript, SQL |
| **Back end** | .NET 6 to 10, ASP.NET Core, Blazor, Spring Boot, Quarkus, FastAPI |
| **Front end** | Angular 14+, React |
| **Cloud & DevOps** | Azure (Functions, AKS, Service Bus, Cosmos DB), Azure DevOps, Docker, Kubernetes, Jenkins, GitHub Actions |
| **Data** | MySQL, PostgreSQL, MongoDB, Apache Spark |
| **Messaging & protocols** | gRPC, SignalR, MQTT, ZeroMQ, REST |
| **Practices** | Clean Architecture, Agile/Scrum, TDD, CI/CD, UML/BPMN modelling, rule engines (Drools, Activiti) |

## Featured projects

| Project | What it is | Stack |
|---------|-----------|-------|
| [**company-highlighter-browser-extension**](https://github.com/Ahmed-Manai/company-highlighter-browser-extension) | Highlights the companies from your own list on any web page, with excluded sites, a popup and a match badge | JavaScript · Manifest V3 |
| [**nexadash**](https://github.com/Ahmed-Manai/nexadash) | An admin dashboard starter with SVG charts, data tables, dark mode, tests and CI. [Live demo](https://ahmed-manai.github.io/nexadash/) | Angular 21 · Material · Tailwind |
| [**User-Management-MS**](https://github.com/Ahmed-Manai/User-Management-MS) | A user management REST microservice with Swagger UI and CI | Java · Spring Boot · MongoDB |
| [**IdentityServer4Pro**](https://github.com/Ahmed-Manai/IdentityServer4Pro) | An OAuth 2.0 / OpenID Connect identity provider built on IdentityServer4 | C# · ASP.NET Core |
| [**React-go-containerized-env**](https://github.com/Ahmed-Manai/React-go-containerized-env) | A three-tier app (React, Node and Go APIs, PostgreSQL) fully containerised with Docker | Docker · Go · Node · React |
| [**ManaiBay**](https://github.com/Ahmed-Manai/ManaiBay) | A client management app with a JWT-secured REST API | React · FastAPI · Cassandra |
| [**Algorithms-Computational**](https://github.com/Ahmed-Manai/Algorithms-Computational) | Classic sorting algorithms in C#, one console project each, built and run in CI | C# · .NET |

## GitHub activity

<p>
  <img src="https://streak-stats.demolab.com/?user=Ahmed-Manai&hide_border=true&theme=tokyonight" alt="GitHub streak"/>
</p>

## Let's connect

I'm open to collaborating on AI and LLM projects, open source, cloud architecture and full-stack work. Reach me by [email](mailto:manai.ahmed.tn@gmail.com), or open an issue or discussion on any of my repositories.
