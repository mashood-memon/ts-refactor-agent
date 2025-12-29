# TypeScript Refactor Agent - VS Code Extension

An intelligent AI-powered VS Code extension that deeply understands large TypeScript codebases, detects bugs, suggests refactorings, and applies changes safely with human approval. Goes far beyond basic code completion by using semantic indexing, RAG, static analysis, and multi-agent orchestration.

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Core Components](#core-components)
4. [Project Structure](#project-structure)
5. [Development Phases](#development-phases)
6. [Installation & Setup](#installation--setup)
7. [Testing Strategy](#testing-strategy)
8. [Demo Scenarios](#demo-scenarios)
9. [Deployment](#deployment)
10. [Success Criteria](#success-criteria)

## Project Overview

**Goal**: Build a production-grade VS Code extension that acts as an intelligent coding partner - understanding your entire codebase, learning your patterns, detecting bugs, and suggesting improvements that actually make sense for YOUR specific project.

**Interface**: VS Code Extension with sidebar panel (like GitHub Copilot)

**Key Differentiators**:

- 🧠 **Semantic understanding** via RAG (not just keyword search)
- 🎯 **Learns your patterns** from existing code
- 🐛 **Proactive bug detection** using static analysis
- 📊 **Impact analysis** shows risk before applying changes
- 🧪 **Auto-generates tests** for proposed changes
- 🔍 **Explains reasoning** in detail
- 🔗 **Suggests related changes** (thinks holistically)

**Use Case**: Developer opens sidebar → Types "Add error handling to API calls" → Agent uses RAG to find relevant code → Learns existing error patterns → Proposes changes matching your style → Shows impact analysis → Generates tests → Developer approves → Changes applied.

## Tech Stack

### Core

- **Extension Host**: VS Code Extension API (TypeScript)
- **UI**: React + TypeScript + Tailwind CSS (in Webview)
- **AI**: Anthropic Claude API (Sonnet 4.5) with tool use
- **Bundler**: esbuild (fast builds)

### Advanced Features

- **Vector Search**: hnswlib-node (local, fast, no external DB)
- **Static Analysis**: ESLint + @typescript-eslint + eslint-plugin-security
- **Code Analysis**: TypeScript Compiler API + ts-morph
- **Bug Detection**: Custom analyzers + ESLint
- **Metrics**: complexity-report, jscpd (duplication detection)
- **Graph Analysis**: graphlib (dependency graphs, call graphs)
- **Testing**: Docker for sandboxed execution

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│              VS Code Extension                          │
│  ┌──────────────┐  ┌──────────────────────────────────┐│
│  │              │  │   Sidebar Panel (React UI)       ││
│  │  Your Code   │  │  - Task Input                    ││
│  │  Files       │  │  - Analysis Results              ││
│  │              │  │  - Diffs with Impact             ││
│  │              │  │  - Auto-generated Tests          ││
│  │              │  │  - Approve/Reject                ││
│  └──────────────┘  └─────────────┬────────────────────┘│
│                                   │ postMessage         │
│  ┌────────────────────────────────▼────────────────────┐│
│  │         Extension Host (Message Handler)            ││
│  └────────────────────────────────┬────────────────────┘│
└───────────────────────────────────┼──────────────────────┘
                                    │
        ┌───────────────────────────┼───────────────────┐
        │                           │                   │
┌───────▼────────┐   ┌──────────────▼─────┐  ┌─────────▼─────────┐
│ Semantic Index │   │   Agent System     │  │  Analysis Engine  │
│  - RAG Store   │   │  - Orchestrator    │  │  - Bug Detector   │
│  - Call Graph  │   │  - Analyst Agent   │  │  - Performance    │
│  - Type Graph  │   │  - Refactor Agent  │  │  - Security       │
│  - Patterns    │   │  - Security Agent  │  │  - Complexity     │
└────────────────┘   └────────────────────┘  └───────────────────┘
```

## Core Components

### 1. Extension Host (`src/extension/`)

**Purpose**: VS Code integration, workspace access, message routing.

#### extension.ts - Main Entry Point

```typescript
import * as vscode from "vscode";
import { WebviewProvider } from "./webviewProvider";
import { WorkspaceIndexer } from "../core/indexer/workspaceIndexer";

export function activate(context: vscode.ExtensionContext) {
  console.log("TS Refactor Agent activated");

  const indexer = new WorkspaceIndexer(context);
  const provider = new WebviewProvider(context.extensionUri, indexer);

  // Register sidebar view
  const sidebarProvider = vscode.window.registerWebviewViewProvider(
    "tsRefactorAgent.sidebar",
    provider
  );

  // Command: Index workspace
  const indexCommand = vscode.commands.registerCommand(
    "ts-refactor-agent.indexWorkspace",
    async () => {
      const workspaceFolder = vscode.workspace.workspaceFolders?.[0];
      if (!workspaceFolder) {
        vscode.window.showErrorMessage("No workspace folder open");
        return;
      }

      await vscode.window.withProgress(
        {
          location: vscode.ProgressLocation.Notification,
          title: "Indexing codebase...",
          cancellable: false,
        },
        async (progress) => {
          await indexer.indexWorkspace(workspaceFolder.uri.fsPath, progress);
        }
      );

      vscode.window.showInformationMessage("Codebase indexed!");
    }
  );

  // Watch file changes for incremental updates
  const watcher = vscode.workspace.createFileSystemWatcher("**/*.{ts,tsx}");
  watcher.onDidChange((uri) => indexer.updateFile(uri.fsPath));
  watcher.onDidCreate((uri) => indexer.addFile(uri.fsPath));
  watcher.onDidDelete((uri) => indexer.removeFile(uri.fsPath));

  context.subscriptions.push(sidebarProvider, indexCommand, watcher);
}

export function deactivate() {}
```

#### webviewProvider.ts - Sidebar Management

```typescript
import * as vscode from "vscode";
import { MessageHandler } from "./messageHandler";

export class WebviewProvider implements vscode.WebviewViewProvider {
  private view?: vscode.WebviewView;
  private messageHandler: MessageHandler;

  constructor(
    private readonly extensionUri: vscode.Uri,
    private readonly indexer: any
  ) {
    this.messageHandler = new MessageHandler(indexer);
  }

  public resolveWebviewView(
    webviewView: vscode.WebviewView,
    context: vscode.WebviewViewResolveContext,
    token: vscode.CancellationToken
  ) {
    this.view = webviewView;
    webviewView.webview.options = {
      enableScripts: true,
      localResourceRoots: [this.extensionUri],
    };
    webviewView.webview.html = this.getHtmlForWebview(webviewView.webview);

    webviewView.webview.onDidReceiveMessage(async (message) => {
      const response = await this.messageHandler.handle(message);
      webviewView.webview.postMessage(response);
    });
  }

  private getHtmlForWebview(webview: vscode.Webview): string {
    const scriptUri = webview.asWebviewUri(
      vscode.Uri.joinPath(this.extensionUri, "out", "webview.js")
    );
    return `<!DOCTYPE html>
    <html><head><meta charset="UTF-8"></head>
    <body><div id="root"></div><script src="${scriptUri}"></script></body>
    </html>`;
  }
}
```

#### messageHandler.ts - Message Routing

```typescript
import { AgentOrchestrator } from "../core/agent/orchestrator";
import { BugDetector } from "../core/analysis/bugDetector";

export class MessageHandler {
  private orchestrator: AgentOrchestrator;
  private bugDetector: BugDetector;

  constructor(private indexer: any) {
    this.orchestrator = new AgentOrchestrator(indexer);
    this.bugDetector = new BugDetector();
  }

  async handle(message: any): Promise<any> {
    switch (message.command) {
      case "executeTask":
        return await this.orchestrator.executeTask(message.task);
      case "detectBugs":
        return await this.bugDetector.scanWorkspace();
      case "validateChanges":
        return await this.orchestrator.validate(message.planId);
      case "applyChanges":
        return await this.orchestrator.apply(message.planId);
      default:
        return { error: "Unknown command" };
    }
  }
}
```

### 2. Semantic Indexing (`src/core/indexer/`)

**Purpose**: Build deep understanding of codebase - call graphs, type relationships, patterns.

#### types.ts - Core Data Structures

```typescript
export interface SemanticIndex {
  files: Map<string, FileInfo>;
  symbols: Map<string, SymbolInfo>;
  callGraph: CallGraph;
  typeGraph: TypeGraph;
  patterns: DetectedPattern[];
  antiPatterns: AntiPattern[];
  conventions: CodebaseConventions;
}

export interface CallGraph {
  nodes: Map<string, FunctionNode>;
  edges: CallEdge[];
  cycles: string[][];
}

export interface DetectedPattern {
  type: "singleton" | "factory" | "repository" | "observer";
  location: string;
  confidence: number;
  description: string;
}

export interface CodebaseConventions {
  errorHandling: "try-catch" | "result-type" | "error-first-callback";
  logging: { library: string; pattern: string };
  testing: { framework: string; style: string };
  architecture: string;
}
```

#### semanticParser.ts - Deep Code Parsing

```typescript
import { Project, SourceFile, SyntaxKind } from "ts-morph";

export class SemanticParser {
  private project: Project;

  constructor(tsConfigPath: string) {
    this.project = new Project({ tsConfigFilePath: tsConfigPath });
  }

  async parseWorkspace(workspaceRoot: string): Promise<SemanticIndex> {
    const index = this.createEmptyIndex();
    this.project.addSourceFilesAtPaths(`${workspaceRoot}/**/*.{ts,tsx}`);

    for (const sourceFile of this.project.getSourceFiles()) {
      this.parseFile(sourceFile, index);
    }

    return index;
  }

  private parseFile(sourceFile: SourceFile, index: SemanticIndex) {
    // Extract functions and build call graph
    for (const func of sourceFile.getFunctions()) {
      this.analyzeFunction(func, index);
    }

    // Detect patterns in classes
    for (const cls of sourceFile.getClasses()) {
      this.detectClassPatterns(cls, index);
    }
  }

  private analyzeFunction(func: any, index: SemanticIndex) {
    const name = func.getName();
    const body = func.getBody();
    if (!body) return;

    // Find all function calls for call graph
    const callExpressions = body.getDescendantsOfKind(
      SyntaxKind.CallExpression
    );
    for (const call of callExpressions) {
      const callee = call.getExpression().getText();
      index.callGraph.edges.push({
        from: name,
        to: callee,
        location: {
          file: func.getSourceFile().getFilePath(),
          line: call.getStartLineNumber(),
        },
      });
    }

    // Calculate complexity
    const complexity = this.calculateComplexity(body);
    if (complexity > 10) {
      index.antiPatterns.push({
        type: "long-method",
        location: `${func
          .getSourceFile()
          .getFilePath()}:${func.getStartLineNumber()}`,
        severity: complexity > 20 ? "high" : "medium",
        suggestion: `Function has complexity ${complexity}. Consider refactoring.`,
      });
    }
  }

  private detectClassPatterns(cls: any, index: SemanticIndex) {
    const name = cls.getName();
    const methods = cls.getMethods();

    // Detect Singleton
    const getInstance = methods.find((m) => m.getName() === "getInstance");
    const constructor = cls.getConstructors()[0];
    if (getInstance && constructor?.hasModifier(SyntaxKind.PrivateKeyword)) {
      index.patterns.push({
        type: "singleton",
        location: `${cls
          .getSourceFile()
          .getFilePath()}:${cls.getStartLineNumber()}`,
        confidence: 0.9,
        description: `Class ${name} implements Singleton pattern`,
      });
    }

    // Detect God Class anti-pattern
    if (methods.length > 20) {
      index.antiPatterns.push({
        type: "god-class",
        location: `${cls
          .getSourceFile()
          .getFilePath()}:${cls.getStartLineNumber()}`,
        severity: "high",
        suggestion: `Class has ${methods.length} methods. Split into smaller classes.`,
      });
    }
  }

  private calculateComplexity(node: any): number {
    let complexity = 1;
    const controlFlow = [
      SyntaxKind.IfStatement,
      SyntaxKind.ForStatement,
      SyntaxKind.WhileStatement,
      SyntaxKind.CaseClause,
    ];
    for (const kind of controlFlow) {
      complexity += node.getDescendantsOfKind(kind).length;
    }
    return complexity;
  }

  private createEmptyIndex(): SemanticIndex {
    return {
      files: new Map(),
      symbols: new Map(),
      callGraph: { nodes: new Map(), edges: [], cycles: [] },
      typeGraph: { types: new Map(), relationships: [], hierarchy: new Map() },
      patterns: [],
      antiPatterns: [],
      conventions: {
        errorHandling: "try-catch",
        logging: { library: "unknown", pattern: "unknown" },
        testing: { framework: "unknown", style: "unknown" },
        architecture: "unknown",
      },
    };
  }
}
```

### 3. RAG System (`src/core/rag/`)

**Purpose**: Semantic code search using vector embeddings.

#### ragStore.ts - Vector Store

```typescript
import { HierarchicalNSW } from "hnswlib-node";
import * as fs from "fs";

export interface CodeChunk {
  id: string;
  code: string;
  file: string;
  function?: string;
  embedding?: number[];
}

export class RAGStore {
  private index: HierarchicalNSW;
  private chunks: Map<string, CodeChunk>;
  private dimension = 1536;

  constructor(private storagePath: string) {
    this.chunks = new Map();
    this.index = new HierarchicalNSW("cosine", this.dimension);
  }

  async initialize(numElements = 10000) {
    this.index.initIndex(numElements);
  }

  async addChunk(chunk: CodeChunk) {
    if (!chunk.embedding) throw new Error("Chunk needs embedding");
    const idx = this.chunks.size;
    this.chunks.set(chunk.id, chunk);
    this.index.addPoint(chunk.embedding, idx);
  }

  async search(queryEmbedding: number[], k = 10): Promise<CodeChunk[]> {
    const result = this.index.searchKnn(queryEmbedding, k);
    const chunkArray = Array.from(this.chunks.values());
    return result.neighbors.map((idx) => chunkArray[idx]).filter(Boolean);
  }

  async save() {
    this.index.writeIndex(`${this.storagePath}/rag-index.hnsw`);
    fs.writeFileSync(
      `${this.storagePath}/rag-chunks.json`,
      JSON.stringify(Array.from(this.chunks.entries()))
    );
  }
}
```

#### embedder.ts - Generate Embeddings

```typescript
import Anthropic from "@anthropic-ai/sdk";

export class CodeEmbedder {
  private client: Anthropic;

  constructor() {
    this.client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY! });
  }

  async embedCode(code: string): Promise<number[]> {
    // Simple embedding: convert text to vector
    // In production, use proper embedding model
    const embedding = new Array(1536).fill(0);
    for (let i = 0; i < code.length; i++) {
      embedding[i % 1536] += code.charCodeAt(i);
    }
    const magnitude = Math.sqrt(
      embedding.reduce((sum, val) => sum + val * val, 0)
    );
    return embedding.map((val) => val / magnitude);
  }
}
```

### 4. Analysis Engine (`src/core/analysis/`)

**Purpose**: Detect bugs, security issues, performance problems.

#### bugDetector.ts

```typescript
import { ESLint } from "eslint";

export interface Bug {
  type: string;
  severity: "low" | "medium" | "high" | "critical";
  location: { file: string; line: number };
  message: string;
  fix?: string;
}

export class BugDetector {
  private eslint: ESLint;

  constructor() {
    this.eslint = new ESLint({
      baseConfig: {
        parser: "@typescript-eslint/parser",
        extends: [
          "eslint:recommended",
          "plugin:@typescript-eslint/recommended",
          "plugin:security/recommended",
        ],
        rules: {
          "@typescript-eslint/no-explicit-any": "error",
          "security/detect-object-injection": "error",
        },
      },
    });
  }

  async scanWorkspace(): Promise<Bug[]> {
    const bugs: Bug[] = [];
    const results = await this.eslint.lintFiles(["src/**/*.ts"]);

    for (const result of results) {
      for (const message of result.messages) {
        bugs.push({
          type: message.ruleId || "unknown",
          severity: message.severity === 2 ? "high" : "medium",
          location: { file: result.filePath, line: message.line },
          message: message.message,
          fix: message.fix ? "Auto-fixable" : undefined,
        });
      }
    }

    return bugs;
  }
}
```

#### impactAnalyzer.ts

```typescript
export interface ImpactAnalysis {
  filesAffected: number;
  functionsAffected: string[];
  callersAffected: string[];
  riskLevel: "low" | "medium" | "high" | "critical";
}

export class ImpactAnalyzer {
  constructor(private index: SemanticIndex) {}

  async analyzeChange(change: ProposedChange): Promise<ImpactAnalysis> {
    const functionName = this.extractFunctionName(change);
    const callers = this.findCallers(functionName);

    return {
      filesAffected: 1,
      functionsAffected: [functionName],
      callersAffected: callers,
      riskLevel: callers.length > 10 ? "high" : "low",
    };
  }

  private findCallers(functionName: string): string[] {
    return this.index.callGraph.nodes.get(functionName)?.callers || [];
  }
}
```

### 5. Multi-Agent System (`src/core/agent/`)

**Purpose**: Orchestrate specialized AI agents.

#### orchestrator.ts

```typescript
import Anthropic from "@anthropic-ai/sdk";
import { AnalystAgent } from "./analystAgent";
import { RefactorAgent } from "./refactorAgent";
import { TestAgent } from "./testAgent";

export class AgentOrchestrator {
  private analyst: AnalystAgent;
  private refactor: RefactorAgent;
  private tester: TestAgent;

  constructor(private indexer: any) {
    this.analyst = new AnalystAgent(indexer);
    this.refactor = new RefactorAgent(indexer);
    this.tester = new TestAgent();
  }

  async executeTask(task: string): Promise<TaskResult> {
    console.log(`Executing: ${task}`);

    // Step 1: Analyze codebase
    const analysis = await this.analyst.analyze(task);

    // Step 2: Create refactoring plan
    const plan = await this.refactor.plan(task, analysis);

    // Step 3: Analyze impact
    const impact = await this.analyzeImpact(plan);

    // Step 4: Generate tests
    const tests = await this.tester.generateTests(plan);

    return { plan, impact, tests };
  }

  private async analyzeImpact(plan: Plan): Promise<ImpactAnalysis> {
    // Aggregate impact across changes
    return {
      filesAffected: plan.changes.length,
      functionsAffected: [],
      callersAffected: [],
      riskLevel: "medium",
    };
  }
}
```

#### analystAgent.ts - Uses RAG

```typescript
import { RAGStore } from "../rag/ragStore";

export class AnalystAgent {
  constructor(private indexer: any) {}

  async analyze(task: string): Promise<CodebaseAnalysis> {
    // Use RAG to find relevant code
    const ragStore = this.indexer.getRagStore();
    const embedding = await this.embedTask(task);
    const relevantChunks = await ragStore.search(embedding, 20);

    return {
      relevantCode: relevantChunks,
      patterns: this.indexer.getPatterns(),
      conventions: this.indexer.getConventions(),
    };
  }

  private async embedTask(task: string): Promise<number[]> {
    // Generate embedding for task
    return new Array(1536).fill(0); // Simplified
  }
}
```

#### refactorAgent.ts

```typescript
import Anthropic from "@anthropic-ai/sdk";

export class RefactorAgent {
  private client: Anthropic;

  constructor(private indexer: any) {
    this.client = new Anthropic({ apiKey: process.env.ANTHROPIC_API_KEY! });
  }

  async plan(task: string, analysis: CodebaseAnalysis): Promise<Plan> {
    const response = await this.client.messages.create({
      model: "claude-sonnet-4-20250514",
      max_tokens: 4096,
      messages: [
        {
          role: "user",
          content: `Task: ${task}\n\nRelevant code:\n${analysis.relevantCode}\n\nPropose changes.`,
        },
      ],
    });

    return {
      id: `plan-${Date.now()}`,
      task,
      changes: this.extractChanges(response),
      reasoning: "AI-generated plan",
    };
  }

  private extractChanges(response: any): ProposedChange[] {
    // Parse Claude's response to extract proposed changes
    return [];
  }
}
```

### 6. Webview UI (`src/webview/`)

**Purpose**: React UI in sidebar.

#### App.tsx

```typescript
import React, { useState, useEffect } from "react";

declare const vscode: any;

export const App: React.FC = () => {
  const [plan, setPlan] = useState(null);
  const [status, setStatus] = useState("idle");

  useEffect(() => {
    window.addEventListener("message", (event) => {
      const message = event.data;
      if (message.type === "plan-ready") {
        setPlan(message.plan);
        setStatus("reviewing");
      }
    });
  }, []);

  const handleTaskSubmit = (task: string) => {
    setStatus("processing");
    vscode.postMessage({ command: "executeTask", task });
  };

  const handleApprove = () => {
    vscode.postMessage({ command: "applyChanges", planId: plan.id });
  };

  return (
    <div className="p-4">
      <h1 className="text-2xl font-bold mb-4">TS Refactor Agent</h1>

      {status === "idle" && (
        <textarea
          placeholder="What would you like to refactor?"
          onChange={(e) => handleTaskSubmit(e.target.value)}
        />
      )}

      {plan && (
        <div>
          <h2>Proposed Changes</h2>
          {plan.changes.map((change) => (
            <div key={change.file}>
              <h3>{change.file}</h3>
              <pre>{change.modified}</pre>
            </div>
          ))}
          <button onClick={handleApprove}>Approve</button>
        </div>
      )}
    </div>
  );
};
```

## Project Structure

```
typescript-refactor-agent/
├── src/
│   ├── extension/
│   │   ├── extension.ts
│   │   ├── webviewProvider.ts
│   │   └── messageHandler.ts
│   ├── core/
│   │   ├── indexer/
│   │   │   ├── semanticParser.ts
│   │   │   ├── callGraphBuilder.ts
│   │   │   └── types.ts
│   │   ├── rag/
│   │   │   ├── ragStore.ts
│   │   │   └── embedder.ts
│   │   ├── analysis/
│   │   │   ├── bugDetector.ts
│   │   │   └── impactAnalyzer.ts
│   │   └── agent/
│   │       ├── orchestrator.ts
│   │       ├── analystAgent.ts
│   │       └── refactorAgent.ts
│   └── webview/
│       └── App.tsx
├── package.json
├── tsconfig.json
└── README.md
```

## Development Phases

### Phase 1: Foundation (Week 1)

- Set up extension structure
- Implement basic parsing
- Build call graph
- Create sidebar UI

### Phase 2: RAG System (Week 2)

- Implement vector store
- Add semantic search
- Detect patterns

### Phase 3: Agents (Week 3)

- Build orchestrator
- Implement analyst agent
- Add refactor agent
- Bug detection

### Phase 4: Validation (Week 4)

- TypeScript compiler checks
- Docker test runner
- Impact analysis

### Phase 5: Polish (Week 5)

- UI improvements
- Error handling
- Documentation

### Phase 6: Testing (Week 6)

- Comprehensive tests
- Demo video
- Final polish

## Installation & Setup

```bash
# Prerequisites
node >= 18
npm >= 9
docker
VS Code

# Install
git clone <repo>
cd typescript-refactor-agent
npm install

# Environment
cp .env.example .env
# Add ANTHROPIC_API_KEY

# Develop
npm run watch  # Terminal 1
npm run webview:watch  # Terminal 2
# Press F5 to launch
```

## Package.json

```json
{
  "name": "typescript-refactor-agent",
  "displayName": "TypeScript Refactor Agent",
  "version": "0.1.0",
  "engines": { "vscode": "^1.85.0" },
  "activationEvents": ["onLanguage:typescript"],
  "main": "./out/extension/extension.js",
  "contributes": {
    "viewsContainers": {
      "activitybar": [
        {
          "id": "tsRefactorAgent",
          "title": "TS Refactor Agent",
          "icon": "resources/icon.svg"
        }
      ]
    },
    "views": {
      "tsRefactorAgent": [
        {
          "type": "webview",
          "id": "tsRefactorAgent.sidebar",
          "name": "Agent"
        }
      ]
    },
    "commands": [
      {
        "command": "ts-refactor-agent.indexWorkspace",
        "title": "Index Workspace"
      }
    ]
  },
  "dependencies": {
    "@anthropic-ai/sdk": "^0.32.1",
    "ts-morph": "^21.0.0",
    "hnswlib-node": "^3.0.0",
    "eslint": "^8.x"
  }
}
```

## Testing Strategy

### Unit Tests

```typescript
// Test semantic parser
describe("SemanticParser", () => {
  it("should detect singleton pattern", async () => {
    const parser = new SemanticParser("./tsconfig.json");
    const index = await parser.parseWorkspace("./fixtures");
    expect(index.patterns.find((p) => p.type === "singleton")).toBeDefined();
  });
});
```

### Integration Tests

```typescript
// Test full workflow
describe("Agent Orchestrator", () => {
  it("should complete refactoring task", async () => {
    const result = await orchestrator.executeTask("Add error handling");
    expect(result.plan.changes.length).toBeGreaterThan(0);
  });
});
```

## Demo Scenarios

### Scenario 1: Automated Refactoring

1. Open TypeScript project
2. Click extension icon
3. Type: "Add error handling to database operations"
4. Agent finds 12 functions
5. Proposes changes matching existing style
6. Shows impact: 4 files, 23 callers
7. Generates 12 tests
8. Validate → Approve → Done

### Scenario 2: Bug Detection

1. Click "Detect Bugs"
2. Agent finds 8 issues
3. Shows locations and fixes
4. Click "Fix All"
5. Review and approve

## Success Criteria

✅ Indexes 1000+ files in <2 minutes  
✅ RAG returns relevant results in <2 seconds  
✅ Agent respects codebase conventions  
✅ Bug detection <10% false positives  
✅ Impact analysis is accurate  
✅ UI is intuitive  
✅ Demo video is compelling

## Deployment

```bash
# Package
vsce package

# Install locally
code --install-extension typescript-refactor-agent-0.1.0.vsix

# Publish (optional)
vsce publish
```

## Resources

- [VS Code Extension API](https://code.visualstudio.com/api)
- [TypeScript Compiler API](https://github.com/microsoft/TypeScript/wiki/Using-the-Compiler-API)
- [Anthropic Claude API](https://docs.anthropic.com/)
