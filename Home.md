<message-content><h1>🌌 Gravity-Gone &amp; ReeferDude: Master Wiki Hub</h1>
<p>&lt;div align=&quot;center&quot;&gt;</p>
<blockquote><p><strong>&quot;Step into your imagination — zero-gravity spatial navigation, voice-driven AI intelligence, and zero-inventory sustainable commerce built from the ground up.&quot;</strong></p>
</blockquote><p><a href="https://www.google.com/search?q=%23-quick-start--cross-platform-runtime">🚀 Quick Start</a> • <a href="https://www.google.com/search?q=%23-wiki-navigation-matrix">🧭 Wiki Navigation Matrix</a> • <a href="https://www.google.com/search?q=%23-system-architecture--domain-boundaries">🧠 Core Architecture</a> • <a href="https://www.google.com/search?q=%23-non-negotiable-operational-guardrails">🛡️ Operational Guardrails</a></p>
<p>&lt;/div&gt;</p>
<h2>🎯 Executive Overview</h2>
<p>Welcome to the <strong>Gravity-Gone &amp; ReeferDude Master Wiki</strong> — the central technical, operational, and creative blueprint for <strong>ReeferDude (<code>reeferdude.com</code>)</strong>, <strong>PotGrowHub (<code>potgrowhub.store</code>)</strong>, <strong>GanjaGoddessAI (<code>ganjagoddessai.com</code>)</strong>, and the underlying <strong>Gravity-Gone</strong> spatial physics and gesture engine.</p>
<p>Rather than locking physics, gestures, and AI orchestration inside a single rigid product, the ecosystem separates <strong>reusable spatial/AI infrastructure</strong> from <strong>domain-specific lifestyle and zero-inventory commerce modules</strong>:</p>
<ul>
<li><strong>ReeferDude</strong>: The flagship zero-gravity spatial universe anchored by <strong>GanjaGroot</strong> (the central botanical avatar) and interactive smoke-to-portal navigation.</li>
<li><strong>PotGrowHub</strong>: The commerce, Print-on-Demand (POD), 3D Print-on-Demand (3DPoD), and sustainable product-sourcing layer operating on a <strong>zero-inventory &quot;Socket&quot; model</strong> with eco-conscious and biodegradable priorities.</li>
<li><strong>GanjaGuru / GanjaGoddessAI</strong>: The voice-enabled conversational guide and hybrid RAG assistant supporting online endpoints as well as offline/local model workflows (such as Ollama / local GGUF runners).</li>
<li><strong>Gravity-Gone Engine</strong>: The pointer, momentum/flick, spatial coordinate, and adaptive rendering layer designed to scale smoothly across mobile devices, desktops, and WebXR/AR/VR environments.</li>
</ul>
<h2>🧭 Wiki Navigation Matrix</h2>

Wiki Section | Focus Area | Key Topics & Deliverables | Status
-- | -- | -- | --
01. Gravity-Gone Engine | Spatial Physics & Gestures | Pointer Events, flick velocity/momentum, boundary damping, layout persistence (Bubba root structure), and adaptive 2D-to-WebGL/WebXR scaling | Active Spec
02. ReeferDude & GanjaGroot | Spatial UX & Brand World | Central botanical core, smoke-to-portal transitions, reduced-motion accessibility, multi-language HUD, and persistent assistant dock | Active Spec
03. GanjaGuru & AI Layer | Conversational & Offline AI | Voice/text intent routing, hybrid local RAG + IndexedDB caching, Ollama / local GGUF integration, and human-in-the-loop guardrails | In Progress
04. Zero-Inventory Commerce | POD, 3DPoD & Eco Sourcing | "We Are The Socket" fulfillment model, biodegradable/sustainable materials, STL/CAD & SVG product blueprints, and catalog verification | In Progress
05. DevOps & Edge Hosting | GitHub Pages & DNS | Root-level project configuration & monetization files, custom domain routing (reeferdude.com, potgrowhub.store), PWA/Service Worker caching | Active Spec
06. Field & Hardware Lab | Cross-Platform Tooling | Windows PowerShell + WSL2 Ubuntu, Chromebook Penguin Linux, Android Termux + PRoot Ubuntu, multi-boot diagnostics, and hardware repurposing | Active Field Notes


<h2>🧠 System Architecture &amp; Domain Boundaries</h2>
<pre>flowchart TB
    subgraph Client[&quot;Client &amp; Spatial Layer (Browser / PWA / WebXR)&quot;]
        GGroot[&quot;🌿 GanjaGroot Core &amp; Smoke Portals&quot;]
        GGEngine[&quot;⚡ Gravity-Gone Physics &amp; Gesture Engine&quot;]
        HUD[&quot;🎛️ HUD, Voice Input &amp; Accessibility Controls&quot;]
    end

    subgraph AI[&quot;Intelligence &amp; Retrieval Layer&quot;]
        Guru[&quot;🤖 GanjaGuru / GanjaGoddessAI&quot;]
        LocalRAG[&quot;💾 IndexedDB Local Knowledge &amp; Cache&quot;]
        LLM[&quot;🧠 Local GGUF / Ollama / Online LLM Gateway&quot;]
    end

    subgraph Commerce[&quot;Zero-Inventory Commerce (&#39;Socket&#39;) Layer&quot;]
        Studio[&quot;🎨 Dream-It Studio (SVG / CAD / 3DPoD Briefs)&quot;]
        Market[&quot;🛍️ Ghost Marketplace (Eco &amp; Hemp Gear)&quot;]
        Guard[&quot;🛑 Verification &amp; Human-Approval Gate&quot;]
    end

    subgraph Edge[&quot;Static Edge &amp; Cross-Platform Tooling&quot;]
        GHPages[&quot;🌐 GitHub Pages &amp; Custom Domains (Root Config)&quot;]
        Workstations[&quot;💻 PowerShell / WSL2 / Penguin / Termux&quot;]
    end

    HUD --&gt; GGEngine
    GGroot &lt;--&gt; GGEngine
    GGEngine --&gt; Studio
    GGEngine --&gt; Market
    HUD --&gt; Guru
    Guru &lt;--&gt; LocalRAG
    Guru &lt;--&gt; LLM
    Guru --&gt; Studio
    Guru --&gt; Market
    Studio --&gt; Guard
    Market --&gt; Guard
    GHPages -.-&gt; Client
    Workstations -.-&gt; GHPages
</pre>
<h3>Subsystem Responsibilities</h3>
<ul>
<li><strong><code>Gravity-Gone</code> Spatial Engine</strong>: Manages pointer capture, drag thresholds, momentum/flick vectors, soft viewport/arena bounds, and automatic state persistence without coupling physics to specific merchandise categories.</li>
<li><strong>Root-Level Deployment Structure</strong>: Keeps project configuration and monetization files in the <strong>project root folder</strong> (not nested inside <code>public/</code>), ensuring clean builds and custom-domain edge resolution across GitHub Pages and DNS providers.</li>
<li><strong>Cross-Platform Development &amp; Field Workflow</strong>: Built to run seamlessly across Windows (PowerShell &amp; WSL2 Ubuntu), Chromebook (Penguin Linux), and Android (Termux &amp; PRoot Ubuntu with USB-C OTG storage), while supporting zero-upfront-cost FOSS tooling and offline-capable local models.</li>
</ul>
<h2>🚀 Quick Start — Cross-Platform Runtime</h2>
<h3>1. Standard Node / Vite Build &amp; Dev Server</h3>
<pre>npm install
npm run typecheck
npm run dev
</pre>
<h3>2. Local Offline LLM Runtime (Ollama / GGUF Workflow)</h3>
<pre># Start local Ollama service with cross-origin access for local browser testing
OLLAMA_ORIGINS=&quot;*&quot; ollama serve

# Pull or run a lightweight local model for fast offline testing
ollama run deepseek-r1:1.5b
</pre>
<h3>3. Android Termux / Linux Diagnostic &amp; Build Check</h3>
<pre># Verify environment, Node runtime, and repository root layout
node -v &amp;&amp; npm -v
ls -la
</pre>
<h2>🛡️ Non-Negotiable Operational Guardrails</h2>
<blockquote><p>[!IMPORTANT]
<strong>Strict Code &amp; Architecture Rules</strong></p>
<ul>
<li><strong>Additive Code Updates Only</strong>: When iterating on existing scripts or modules, preserve all existing imports, variables, types, and logic — never truncate or silently drop prior functionality.</li>
<li><strong>Root Folder Placement</strong>: Place project configuration and monetization files in the <strong>project root folder</strong>, never inside <code>public/</code>.</li>
<li><strong>Folder Naming Convention</strong>: Use <code><strong>Bubba</strong></code> as the designated main folder name where specified in project configurations rather than <code>Hubba</code>.</li>
</ul>
</blockquote><blockquote><p>[!WARNING]
<strong>Commerce, Sourcing &amp; Scope Guardrails</strong></p>
<ul>
<li><strong>No Unverified Inventory Claims</strong>: Clearly distinguish discovered/draft concepts and catalog items from verified, active fulfillment options.</li>
<li><strong>Human Approval Before Spend or Orders</strong>: Never auto-commit real funds, place supplier orders, or trigger live payment/checkout actions without explicit human review and approval.</li>
<li><strong>Eco &amp; Sustainable Sourcing First</strong>: Prioritize eco-friendly, sustainable, and biodegradable materials across POD, 3DPoD, and marketplace recommendations.</li>
<li><strong>Accurate Scope</strong>: Keep ReeferDude and PotGrowHub focused on zero-inventory commerce, 3DPoD/POD creation, lifestyle gear, and AI assistance — not centered on cultivation.</li>
</ul>
</blockquote><h2>🗺️ Suggested Wiki Page Tree</h2>
<p>Create these companion pages in your GitHub Wiki sidebar (<code>_Sidebar.md</code>) as each subsystem matures:</p>
<ol>
<li><code>Home</code> <em>(This Page — Master Overview, Guardrails &amp; Quick Start)</em></li>
<li><code>Gravity-Gone-Physics-Engine</code> <em>(Pointer gestures, flick momentum, bounds, and 2D-to-WebXR scaling)</em></li>
<li><code>GanjaGroot-and-Spatial-UX</code> <em>(Central avatar, smoke portals, reduced motion, and multi-language HUD)</em></li>
<li><code>GanjaGuru-AI-and-Offline-RAG</code> <em>(Voice/text routing, IndexedDB local knowledge, and Ollama/GGUF integration)</em></li>
<li><code>Zero-Inventory-POD-and-3DPoD</code> <em>(Dream-It Studio blueprints, biodegradable materials, and catalog guardrails)</em></li>
<li><code>GitHub-Pages-and-Domain-Setup</code> <em>(Root config placement, custom domains, PWA manifest, and Service Worker)</em></li>
<li><code>Field-Toolkit-and-Hardware-Lab</code> <em>(PowerShell, WSL2, Penguin Linux, Termux, and hardware diagnostic notes)</em></li>
</ol>
<p>Would you like me to generate a matching <code>_Sidebar.md</code> for your GitHub Wiki or build out the <code>Gravity-Gone-Physics-Engine</code> wiki page next?</p>
</message-content>🌌 Gravity-Gone & ReeferDude: Master Wiki Hub
<div align="center">
> "Step into your imagination — zero-gravity spatial navigation, voice-driven AI intelligence, and zero-inventory sustainable commerce built from the ground up."
> 
[🚀 Quick Start](https://www.google.com/search?q=%23-quick-start--cross-platform-runtime) • [🧭 Wiki Navigation Matrix](https://www.google.com/search?q=%23-wiki-navigation-matrix) • [🧠 Core Architecture](https://www.google.com/search?q=%23-system-architecture--domain-boundaries) • [🛡️ Operational Guardrails](https://www.google.com/search?q=%23-non-negotiable-operational-guardrails)
</div>
🎯 Executive Overview
Welcome to the Gravity-Gone & ReeferDude Master Wiki — the central technical, operational, and creative blueprint for ReeferDude (reeferdude.com), PotGrowHub (potgrowhub.store), GanjaGoddessAI (ganjagoddessai.com), and the underlying Gravity-Gone spatial physics and gesture engine.
Rather than locking physics, gestures, and AI orchestration inside a single rigid product, the ecosystem separates reusable spatial/AI infrastructure from domain-specific lifestyle and zero-inventory commerce modules:
 * ReeferDude: The flagship zero-gravity spatial universe anchored by GanjaGroot (the central botanical avatar) and interactive smoke-to-portal navigation.
 * PotGrowHub: The commerce, Print-on-Demand (POD), 3D Print-on-Demand (3DPoD), and sustainable product-sourcing layer operating on a zero-inventory "Socket" model with eco-conscious and biodegradable priorities.
 * GanjaGuru / GanjaGoddessAI: The voice-enabled conversational guide and hybrid RAG assistant supporting online endpoints as well as offline/local model workflows (such as Ollama / local GGUF runners).
 * Gravity-Gone Engine: The pointer, momentum/flick, spatial coordinate, and adaptive rendering layer designed to scale smoothly across mobile devices, desktops, and WebXR/AR/VR environments.
🧭 Wiki Navigation Matrix
| Wiki Section | Focus Area | Key Topics & Deliverables | Status |
|---|---|---|---|
| 01. Gravity-Gone Engine | Spatial Physics & Gestures | Pointer Events, flick velocity/momentum, boundary damping, layout persistence (Bubba root structure), and adaptive 2D-to-WebGL/WebXR scaling | Active Spec |
| 02. ReeferDude & GanjaGroot | Spatial UX & Brand World | Central botanical core, smoke-to-portal transitions, reduced-motion accessibility, multi-language HUD, and persistent assistant dock | Active Spec |
| 03. GanjaGuru & AI Layer | Conversational & Offline AI | Voice/text intent routing, hybrid local RAG + IndexedDB caching, Ollama / local GGUF integration, and human-in-the-loop guardrails | In Progress |
| 04. Zero-Inventory Commerce | POD, 3DPoD & Eco Sourcing | "We Are The Socket" fulfillment model, biodegradable/sustainable materials, STL/CAD & SVG product blueprints, and catalog verification | In Progress |
| 05. DevOps & Edge Hosting | GitHub Pages & DNS | Root-level project configuration & monetization files, custom domain routing (reeferdude.com, potgrowhub.store), PWA/Service Worker caching | Active Spec |
| 06. Field & Hardware Lab | Cross-Platform Tooling | Windows PowerShell + WSL2 Ubuntu, Chromebook Penguin Linux, Android Termux + PRoot Ubuntu, multi-boot diagnostics, and hardware repurposing | Active Field Notes |
🧠 System Architecture & Domain Boundaries
flowchart TB
    subgraph Client["Client & Spatial Layer (Browser / PWA / WebXR)"]
        GGroot["🌿 GanjaGroot Core & Smoke Portals"]
        GGEngine["⚡ Gravity-Gone Physics & Gesture Engine"]
        HUD["🎛️ HUD, Voice Input & Accessibility Controls"]
    end

    subgraph AI["Intelligence & Retrieval Layer"]
        Guru["🤖 GanjaGuru / GanjaGoddessAI"]
        LocalRAG["💾 IndexedDB Local Knowledge & Cache"]
        LLM["🧠 Local GGUF / Ollama / Online LLM Gateway"]
    end

    subgraph Commerce["Zero-Inventory Commerce ('Socket') Layer"]
        Studio["🎨 Dream-It Studio (SVG / CAD / 3DPoD Briefs)"]
        Market["🛍️ Ghost Marketplace (Eco & Hemp Gear)"]
        Guard["🛑 Verification & Human-Approval Gate"]
    end

    subgraph Edge["Static Edge & Cross-Platform Tooling"]
        GHPages["🌐 GitHub Pages & Custom Domains (Root Config)"]
        Workstations["💻 PowerShell / WSL2 / Penguin / Termux"]
    end

    HUD --> GGEngine
    GGroot <--> GGEngine
    GGEngine --> Studio
    GGEngine --> Market
    HUD --> Guru
    Guru <--> LocalRAG
    Guru <--> LLM
    Guru --> Studio
    Guru --> Market
    Studio --> Guard
    Market --> Guard
    GHPages -.-> Client
    Workstations -.-> GHPages

Subsystem Responsibilities
 * Gravity-Gone Spatial Engine: Manages pointer capture, drag thresholds, momentum/flick vectors, soft viewport/arena bounds, and automatic state persistence without coupling physics to specific merchandise categories.
 * Root-Level Deployment Structure: Keeps project configuration and monetization files in the project root folder (not nested inside public/), ensuring clean builds and custom-domain edge resolution across GitHub Pages and DNS providers.
 * Cross-Platform Development & Field Workflow: Built to run seamlessly across Windows (PowerShell & WSL2 Ubuntu), Chromebook (Penguin Linux), and Android (Termux & PRoot Ubuntu with USB-C OTG storage), while supporting zero-upfront-cost FOSS tooling and offline-capable local models.
🚀 Quick Start — Cross-Platform Runtime
1. Standard Node / Vite Build & Dev Server
npm install
npm run typecheck
npm run dev

2. Local Offline LLM Runtime (Ollama / GGUF Workflow)
# Start local Ollama service with cross-origin access for local browser testing
OLLAMA_ORIGINS="*" ollama serve

# Pull or run a lightweight local model for fast offline testing
ollama run deepseek-r1:1.5b

3. Android Termux / Linux Diagnostic & Build Check
# Verify environment, Node runtime, and repository root layout
node -v && npm -v
ls -la

🛡️ Non-Negotiable Operational Guardrails
> [!IMPORTANT]
> Strict Code & Architecture Rules
>  * Additive Code Updates Only: When iterating on existing scripts or modules, preserve all existing imports, variables, types, and logic — never truncate or silently drop prior functionality.
>  * Root Folder Placement: Place project configuration and monetization files in the project root folder, never inside public/.
>  * Folder Naming Convention: Use Bubba as the designated main folder name where specified in project configurations rather than Hubba.
> 
> [!WARNING]
> Commerce, Sourcing & Scope Guardrails
>  * No Unverified Inventory Claims: Clearly distinguish discovered/draft concepts and catalog items from verified, active fulfillment options.
>  * Human Approval Before Spend or Orders: Never auto-commit real funds, place supplier orders, or trigger live payment/checkout actions without explicit human review and approval.
>  * Eco & Sustainable Sourcing First: Prioritize eco-friendly, sustainable, and biodegradable materials across POD, 3DPoD, and marketplace recommendations.
>  * Accurate Scope: Keep ReeferDude and PotGrowHub focused on zero-inventory commerce, 3DPoD/POD creation, lifestyle gear, and AI assistance — not centered on cultivation.
> 
🗺️ Suggested Wiki Page Tree
Create these companion pages in your GitHub Wiki sidebar (_Sidebar.md) as each subsystem matures:
 * Home (This Page — Master Overview, Guardrails & Quick Start)
 * Gravity-Gone-Physics-Engine (Pointer gestures, flick momentum, bounds, and 2D-to-WebXR scaling)
 * GanjaGroot-and-Spatial-UX (Central avatar, smoke portals, reduced motion, and multi-language HUD)
 * GanjaGuru-AI-and-Offline-RAG (Voice/text routing, IndexedDB local knowledge, and Ollama/GGUF integration)
 * Zero-Inventory-POD-and-3DPoD (Dream-It Studio blueprints, biodegradable materials, and catalog guardrails)
 * GitHub-Pages-and-Domain-Setup (Root config placement, custom domains, PWA manifest, and Service Worker)
 * Field-Toolkit-and-Hardware-Lab (PowerShell, WSL2, Penguin Linux, Termux, and hardware diagnostic notes)
Would you like me to generate a matching _Sidebar.md for your GitHub Wiki or build out the Gravity-Gone-Physics-Engine wiki page next?