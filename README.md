<h1 align="center">👋 Ciao, sono Marco Morello</h1>

<p align="center">
  <strong>Sviluppatore Software C# / .NET · 15+ anni nell'industria regolamentata · Sistemi Critici & Automazione</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET%2010-512BD4?logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET%20MAUI-512BD4?logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/EF%20Core-512BD4?logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/JWT-black?logo=jsonwebtokens"/>
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/marco-morello-b43b2a108/">
    <img src="https://img.shields.io/badge/LinkedIn-Marco%20Morello-blue?logo=linkedin"/>
  </a>
  <a href="http://www.ilviaggiodelprogrammatore.com">
    <img src="https://img.shields.io/badge/Blog-ilviaggiodelprogrammatore.com-green"/>
  </a>
</p>

<p align="center">
  <a href="#-chi-sono">🇮🇹 Versione Italiana</a> · <a href="#-english-version">🇬🇧 English Version</a>
</p>

---

> *"Ho passato 15 anni a capire come si rompe un macchinario, perché si ferma una linea e come si documenta un intervento. Oggi scrivo il software che avrei voluto avere quando ero dall'altra parte."*

---

## 🏭 Chi sono

**Collego il mondo della produzione industriale allo sviluppo software in C# e .NET.**

Il mio percorso parte dal campo, non da un'aula universitaria: oltre 15 anni su impianti alimentari, macchinari farmaceutici GMP e linee siderurgiche che non possono fermarsi. Da diversi anni applico questo stesso metodo diagnostico allo sviluppo software, portando nel codice la disciplina richiesta in fabbrica: tracciabilità, architettura pulita, uso quotidiano di agenti AI per accelerare analisi e testing, e zero tolleranza per gli errori su sistemi critici.

**Il percorso che ha costruito il mio approccio:**
- ⚙️ **Montatore meccanico per aziende siderurgiche** *(attuale)* — installazione, collaudo e manutenzione di macchinari da catena di produzione
- 🧺 **Manutentore guasti in lavanderia industriale ospedaliera** *(1,5 anni)* — continuità operativa su impianti a servizio degli ospedali del Nord Italia
- 💊 **Manutentore meccanico nel settore farmaceutico** *(6 anni)* — macchinari GMP, documentazione FDA e gestione interventi in ambienti ad alta regolamentazione
- 🏠 **Agente immobiliare** *(4 anni)* — analisi delle esigenze, trattative complesse e gestione della documentazione tecnica
- 🏭 **Conduttore di impianti in azienda alimentare** *(5 anni)* — gestione linee di produzione, controllo qualità e manutenzione ordinaria

Chi scrive software spesso non ha mai visto una linea ferma alle 3 di notte; chi lavora in officina spesso subisce gestionali pensati lontano dal reparto. Il mio punto di forza è parlare entrambe le lingue.

---

## 🛠️ Progetti principali

### 🔌 [PlcBridge](https://github.com/Mugen85/PlcBridge) — *TCP/IP bridge per comunicazione industriale* *(in sviluppo attivo)*
Il punto d'incontro diretto tra il mio background industriale e lo sviluppo software: un simulatore e bridge **C# / .NET 10** per la comunicazione TCP/IP con PLC, progettato per integrare software gestionali e hardware di fabbrica.

- **Architettura e affidabilità:** **Clean Architecture** a layer separati (`Core`, `Infrastructure`, `Worker`, `Tests`), `.NET Generic Host` con `BackgroundService` per il polling asincrono e gestione della concorrenza con `lock` e `CancellationToken` per uno shutdown pulito.
- **Osservabilità e qualità:** logging strutturato con **Serilog** (rotazione e retention), TUI di monitoraggio in tempo reale con **Spectre.Console**, suite di test **xUnit** e pipeline **CI/CD** su GitHub Actions.
- **Valore di dominio:** progettato sapendo già cosa serve a un sistema che dialoga con un PLC per restare stabile e diagnosticabile.

---

### 🏍️ [MotoLogPro](https://github.com/Mugen85/MotoLogPro) — *Gestione officina moto* *(in sviluppo attivo)*
Applicazione **.NET MAUI + Web API** per digitalizzare il flusso operativo di un'officina motociclistica: anagrafica clienti, accettazione, storico veicoli e tracciamento interventi.

- **Stack e struttura:** architettura client-server con netta separazione dei layer, autenticazione **JWT**, persistenza relazionale con **Entity Framework Core** e documentazione endpoint tramite **Swagger**.
- **Valore di dominio:** elimina i fogli volanti in officina traducendo processi reali di manutenzione in flussi digitali lineari.

---

### 🔧 [MechTools](https://github.com/Mugen85/MechTools) — *App per meccanici da officina*
Applicazione **multipiattaforma (Windows + Android)** in **.NET MAUI**, nata da un'esigenza operativa concreta: avere calcoli tecnici e tabelle di riferimento immediati mentre si montano macchinari in trasferta o in officina.

- **Prova sul campo:** la utilizzo personalmente ogni giorno sul lavoro — interfaccia essenziale, zero fronzoli e risposta immediata pensata per chi ha le mani sporche e poco tempo.

---

### 💰 [WalletWise](https://github.com/Mugen85/wallet-wise-maui-app) — *Gestione finanze personali*
Applicazione **multipiattaforma (Windows + Android)** in **.NET MAUI** per il controllo di entrate, uscite, categorie e storico transazioni.

- **Focus tecnico:** progetto che ha consolidato la padronanza del pattern **MVVM**, della persistenza locale dei dati e della progettazione di interfacce mobile pulite.

---

## 🧰 Tech Stack

![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white) ![.NET](https://img.shields.io/badge/.NET%2010-512BD4?logo=dotnet&logoColor=white) ![MAUI](https://img.shields.io/badge/.NET%20MAUI-512BD4?logo=dotnet&logoColor=white) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?logo=dotnet&logoColor=white) ![Blazor](https://img.shields.io/badge/Blazor%20WASM-512BD4?logo=blazor&logoColor=white) ![EF Core](https://img.shields.io/badge/EF%20Core-512BD4?logo=dotnet&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-black?logo=jsonwebtokens) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?logo=swagger&logoColor=black) ![Clean Architecture](https://img.shields.io/badge/Clean%20Architecture-2E8B57) ![xUnit](https://img.shields.io/badge/xUnit-512BD4) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white) ![OpenAI API](https://img.shields.io/badge/OpenAI%20API-412991?logo=openai&logoColor=white) ![AI Coding Agents](https://img.shields.io/badge/AI%20Coding%20Agents-1A73E8?logo=googlegemini&logoColor=white) ![LLM Integration](https://img.shields.io/badge/LLM%20Integration-111827?logo=anthropic&logoColor=white) ![Visual Studio](https://img.shields.io/badge/Visual%20Studio-5C2D91?logo=visualstudio&logoColor=white) ![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)

---

## 🎯 Dove porto valore & Cosa cerco

Il mio obiettivo è contribuire come **Software Developer C# / .NET** in team che sviluppano applicazioni industriali, gestionali o per l'automazione. La conoscenza diretta di impianti, manutenzione e normative non è un semplice dettaglio biografico: riduce i tempi di analisi e aiuta a scrivere software più aderente alla realtà operativa.

**I contesti in cui posso fare la differenza:**
- Aziende che sviluppano **software per il settore manifatturiero, industriale, logistico o gestionale**
- Team tecnici che puntano su **clean code**, architetture manutenibili e crescita ingegneristica continua
- Realtà in cui la **competenza di dominio** e la capacità di risolvere problemi concreti pesano quanto il percorso accademico

---

## 📩 Parliamone

Se stai cercando un profilo **C# / .NET** con solide basi architetturali e una comprensione reale dei processi produttivi, o vuoi confrontarti su uno dei progetti qui sopra:

- 📧 **[doppiam1@gmail.com](mailto:doppiam1@gmail.com)**
- 🔗 [LinkedIn — Marco Morello](https://www.linkedin.com/in/marco-morello-b43b2a108)
- 🌐 [Blog & Portfolio — ilviaggiodelprogrammatore.com](https://www.ilviaggiodelprogrammatore.com/)

---

# 🇬🇧 English Version

<h1 align="center">👋 Hi, I'm Marco Morello</h1>

<p align="center">
  <strong>C# / .NET Software Developer · 15+ Years in Regulated Industrial Environments · Critical Systems & Automation</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET%2010-512BD4?logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/.NET%20MAUI-512BD4?logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/ASP.NET%20Core-512BD4?logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/EF%20Core-512BD4?logo=dotnet&logoColor=white"/>
  <img src="https://img.shields.io/badge/JWT-black?logo=jsonwebtokens"/>
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white"/>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/marco-morello-b43b2a108/">
    <img src="https://img.shields.io/badge/LinkedIn-Marco%20Morello-blue?logo=linkedin"/>
  </a>
  <a href="http://www.ilviaggiodelprogrammatore.com">
    <img src="https://img.shields.io/badge/Blog-ilviaggiodelprogrammatore.com-green"/>
  </a>
</p>

---

> *"I spent 15 years understanding how a machine breaks down, why a production line stops, and how to document a maintenance job. Now I write the software I wish I'd had when I was on the other side."*

---

## 🏭 About Me

**Bridging industrial operations and C# / .NET software engineering.**

My background starts in the field, not a university lecture hall: 15+ years across food-manufacturing plants, GMP pharmaceutical machinery, and steelworks production lines that cannot afford unplanned downtime. For several years now, I have been applying that same diagnostic discipline to software development — building maintainable systems with traceability, clean architecture, daily AI-assisted engineering workflows, and zero tolerance for failure on critical operations.

**The experience behind my engineering mindset:**
- ⚙️ **Mechanical assembler for steelworks companies** *(current)* — installation, commissioning, and maintenance of production-line machinery
- 🧺 **Breakdown maintenance technician in an industrial hospital laundry** *(1.5 years)* — operational continuity for plants serving hospitals across northern Italy
- 💊 **Mechanical maintenance technician in the pharmaceutical sector** *(6 years)* — GMP machinery, FDA documentation, and strict compliance in highly regulated environments
- 🏠 **Real estate agent** *(4 years)* — client discovery, negotiation, and technical documentation management
- 🏭 **Production line operator in a food manufacturing company** *(5 years)* — line operations, quality control, and preventive maintenance

Software teams rarely see a production line stalled at 3 AM; maintenance crews often struggle with management tools designed far from the shop floor. My edge is speaking both languages fluently.

---

## 🛠️ Main Projects

### 🔌 [PlcBridge](https://github.com/Mugen85/PlcBridge) — *TCP/IP bridge for industrial communication* *(actively in development)*
The direct bridge between my industrial background and software engineering: a **C# / .NET 10** TCP/IP simulator and communication bridge for PLCs, built to connect enterprise software with factory-floor hardware.

- **Architecture & reliability:** **Clean Architecture** across separated layers (`Core`, `Infrastructure`, `Worker`, `Tests`), `.NET Generic Host` with `BackgroundService` for asynchronous polling, and thread-safe concurrency using `lock` and `CancellationToken` for graceful shutdowns.
- **Observability & quality:** structured logging with **Serilog** (rotation and retention), a real-time monitoring TUI built with **Spectre.Console**, an **xUnit** test suite, and a **CI/CD** pipeline on GitHub Actions.
- **Domain value:** engineered with firsthand knowledge of what a PLC-connected service needs to remain resilient and easy to diagnose.

---

### 🏍️ [MotoLogPro](https://github.com/Mugen85/MotoLogPro) — *Motorcycle workshop management* *(actively in development)*
A **.NET MAUI + Web API** solution designed to streamline daily operations in a motorcycle workshop: customers, service orders, vehicle history, and maintenance tracking.

- **Stack & structure:** client-server architecture with clear layer separation, **JWT authentication**, relational persistence with **Entity Framework Core**, and interactive API documentation via **Swagger**.
- **Domain value:** replaces scattered paper notes with structured, traceable service workflows modeled on real shop operations.

---

### 🔧 [MechTools](https://github.com/Mugen85/MechTools) — *Workshop tool app for mechanics*
A **cross-platform (Windows + Android)** application built with **.NET MAUI**, born from a practical need on the shop floor: instant technical calculations and reference tables while assembling machinery.

- **Field-tested:** I use it personally on the job every day — a clean, zero-scroll interface built for technicians with dirty hands and tight schedules.

---

### 💰 [WalletWise](https://github.com/Mugen85/wallet-wise-maui-app) — *Personal finance management*
A **cross-platform (Windows + Android)** application built with **.NET MAUI** for tracking income, expenses, categories, and transaction history.

- **Technical focus:** solidified hands-on mastery of the **MVVM** pattern, local data persistence, and clean mobile UX.

---

## 🧰 Tech Stack

![C#](https://img.shields.io/badge/C%23-239120?logo=csharp&logoColor=white) ![.NET](https://img.shields.io/badge/.NET%2010-512BD4?logo=dotnet&logoColor=white) ![MAUI](https://img.shields.io/badge/.NET%20MAUI-512BD4?logo=dotnet&logoColor=white) ![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-512BD4?logo=dotnet&logoColor=white) ![Blazor](https://img.shields.io/badge/Blazor%20WASM-512BD4?logo=blazor&logoColor=white) ![EF Core](https://img.shields.io/badge/EF%20Core-512BD4?logo=dotnet&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white) ![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?logo=microsoftsqlserver&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-black?logo=jsonwebtokens) ![Swagger](https://img.shields.io/badge/Swagger-85EA2D?logo=swagger&logoColor=black) ![Clean Architecture](https://img.shields.io/badge/Clean%20Architecture-2E8B57) ![xUnit](https://img.shields.io/badge/xUnit-512BD4) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white) ![OpenAI API](https://img.shields.io/badge/OpenAI%20API-412991?logo=openai&logoColor=white) ![AI Coding Agents](https://img.shields.io/badge/AI%20Coding%20Agents-1A73E8?logo=googlegemini&logoColor=white) ![LLM Integration](https://img.shields.io/badge/LLM%20Integration-111827?logo=anthropic&logoColor=white) ![Visual Studio](https://img.shields.io/badge/Visual%20Studio-5C2D91?logo=visualstudio&logoColor=white) ![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?logo=visualstudiocode&logoColor=white)

---

## 🎯 Where I Add Value & What I'm Looking For

My goal is to contribute as a **C# / .NET Software Developer** on teams building industrial, enterprise, or automation software. Direct experience with machinery, maintenance, and regulatory standards is more than a biographical note — it shortens discovery cycles and results in software built for real-world reliability.

**Environments where I make an immediate impact:**
- Companies developing **software for manufacturing, industrial, logistics, or business management domains**
- Engineering teams that value **clean code**, solid architecture, and continuous technical growth
- Organizations where **domain expertise** and practical problem-solving carry as much weight as a traditional academic path

---

## 📩 Let's Connect

If you're looking for a **C# / .NET** developer with strong architectural foundations and real-world operational insight — or want to discuss any of the projects above:

- 📧 **[doppiam1@gmail.com](mailto:doppiam1@gmail.com)**
- 🔗 [LinkedIn — Marco Morello](https://www.linkedin.com/in/marco-morello-b43b2a108)
- 🌐 [Blog & Portfolio — ilviaggiodelprogrammatore.com](https://www.ilviaggiodelprogrammatore.com/)
