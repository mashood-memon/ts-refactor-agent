# TypeScript Refactor Agent - VS Code Extension

An AI-powered VS Code extension that safely refactors TypeScript codebases with human-in-the-loop approval. Demonstrates agentic workflows, tool use, and safety-first design principles.

## Project Overview

**Goal**: Build a VS Code extension that understands large TypeScript repos, proposes scoped code changes, validates them with tests, and requires human approval before applying diffs.

**Interface**: VS Code Extension with Webview UI (React-based panel inside VS Code)

**Use Case**: Developer opens VS Code → Opens a TypeScript project → Opens command palette → Runs "TS Refactor: Start Agent" → Panel opens → Types task "Add error handling to all API calls" → Agent shows diffs in panel → Runs tests → Developer clicks approve → Changes applied to workspace files.

**Why Extension over Web App**: Direct access to workspace files, integrated into developer workflow, no clunky file imports, uses VS Code's native diff viewer, feels like a real developer tool.

## Tech Stack

- **Extension Host**: VS Code Extension API (TypeScript)
- **UI**: React + TypeScript + Tailwind CSS (in Webview)
- **Bundler**: esbuild or webpack (for webview)
- **AI**: Anthropic Claude API (Sonnet 4.5) with tool use
- **Code Analysis**: TypeScript Compiler API
- **Testing**: Docker for sandboxed test execution
- **Storage**: VS Code workspace state + file system

## Architecture

```
┌─────────────────────────────────────┐
│        VS Code Window               │
│  ┌───────────────────────────────┐  │
│  │   Webview Panel (React UI)    │  │
│  │  - Task input                 │  │
│  │  - Plan viewer                │  │
│  │  - Diff viewer                │  │
│  │  - Approval buttons           │  │
│  └──────────┬────────────────────┘  │
│             │ postMessage            │
│  ┌──────────▼────────────────────┐  │
│  │   Extension Host (Node.js)    │  │
│  │  - Command handlers           │  │
│  │  - Message router             │  │
│  │  - Workspace file access      │  │
│  └──────────┬────────────────────┘  │
└─────────────┼────────────────────────┘
              │
     ┌────────┴─────────┬──────────┬─────────┐
     │                  │          │         │
┌────▼─────┐  ┌────────▼───┐  ┌───▼──────┐ ┌──▼──────┐
│ Indexer  │  │ Agent Loop │  │Validator │ │ Applier │
│ Engine   │  │ (Claude)   │  │ (Docker) │ │         │
└──────────┘  └────────────┘  └──────────┘ └─────────┘
```

## Core Components

### 1. Extension Host (`src/extension/`)

**Purpose**: VS Code extension entry point, handles commands, manages webview, accesses workspace files.

**Key Files**:

- `extension.ts` - Main extension activation and command registration
- `webviewProvider.ts` - Creates and manages the webview panel
- `messageHandler.ts` - Routes messages between webview and backend
- `workspaceManager.ts` - Reads/writes workspace files

**Extension Activation**:

```typescript
// src/extension/extension.ts
import * as vscode from "vscode";
import { WebviewProvider } from "./webviewProvider";

export function activate(context: vscode.ExtensionContext) {
  console.log("TS Refactor Agent is now active");

  // Register webview provider
  const provider = new WebviewProvider(context.extensionUri);

  // Register command to open the agent panel
  const openCommand = vscode.commands.registerCommand(
    "ts-refactor-agent.start",
    () => {
      provider.createOrShow(context.extensionUri);
    }
  );

  // Register command to index current workspace
  const indexCommand = vscode.commands.registerCommand(
    "ts-refactor-agent.indexWorkspace",
    async () => {
      const workspaceFolder = vscode.workspace.workspaceFolders?.[0];
      if (!workspaceFolder) {
        vscode.window.showErrorMessage("No workspace folder open");
        return;
      }
      await provider.indexWorkspace(workspaceFolder.uri.fsPath);
    }
  );

  context.subscriptions.push(openCommand, indexCommand);
}

export function deactivate() {}
```

**Webview Provider**:

```typescript
// src/extension/webviewProvider.ts
import * as vscode from "vscode";
import { MessageHandler } from "./messageHandler";

export class WebviewProvider {
  private panel: vscode.WebviewPanel | undefined;
  private messageHandler: MessageHandler;

  constructor(private readonly extensionUri: vscode.Uri) {
    this.messageHandler = new MessageHandler();
  }

  public createOrShow(extensionUri: vscode.Uri) {
    const column = vscode.window.activeTextEditor?.viewColumn;

    // If panel exists, reveal it
    if (this.panel) {
      this.panel.reveal(column);
      return;
    }

    // Create new panel
    this.panel = vscode.window.createWebviewPanel(
      "tsRefactorAgent",
      "TS Refactor Agent",
      column || vscode.ViewColumn.One,
      {
        enableScripts: true,
        retainContextWhenHidden: true,
        localResourceRoots: [
          vscode.Uri.joinPath(extensionUri, "out"),
          vscode.Uri.joinPath(extensionUri, "webview-ui/build"),
        ],
      }
    );

    this.panel.webview.html = this.getWebviewContent(
      this.panel.webview,
      extensionUri
    );

    // Handle messages from webview
    this.panel.webview.onDidReceiveMessage(async (message) => {
      const response = await this.messageHandler.handle(message);
      this.panel?.webview.postMessage(response);
    });

    // Clean up when panel is closed
    this.panel.onDidDispose(() => {
      this.panel = undefined;
    });
  }

  public async indexWorkspace(workspacePath: string) {
    // Send message to webview that indexing started
    this.panel?.webview.postMessage({
      type: "indexing-started",
      path: workspacePath,
    });

    // Trigger actual indexing (handled by messageHandler)
    await this.messageHandler.handle({
      command: "index",
      repoPath: workspacePath,
    });
  }

  private getWebviewContent(
    webview: vscode.Webview,
    extensionUri: vscode.Uri
  ): string {
    const scriptUri = webview.asWebviewUri(
      vscode.Uri.joinPath(extensionUri, "out", "webview.js")
    );
    const styleUri = webview.asWebviewUri(
      vscode.Uri.joinPath(extensionUri, "out", "webview.css")
    );

    return `<!DOCTYPE html>
    <html lang="en">
    <head>
      <meta charset="UTF-8">
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
      <link href="${styleUri}" rel="stylesheet">
      <title>TS Refactor Agent</title>
    </head>
    <body>
      <div id="root"></div>
      <script src="${scriptUri}"></script>
    </body>
    </html>`;
  }
}
```

**Message Handler**:

```typescript
// src/extension/messageHandler.ts
import { Indexer } from "../core/indexer/indexer";
import { AgentExecutor } from "../core/agent/executor";
import { Validator } from "../core/validator/validator";
import { Applier } from "../core/applier/applier";

export interface Message {
  command: string;
  [key: string]: any;
}

export class MessageHandler {
  private indexer: Indexer;
  private agent: AgentExecutor;
  private validator: Validator;
  private applier: Applier;

  constructor() {
    this.indexer = new Indexer();
    this.agent = new AgentExecutor();
    this.validator = new Validator();
    this.applier = new Applier();
  }

  async handle(message: Message): Promise<any> {
    switch (message.command) {
      case "index":
        return await this.handleIndex(message.repoPath);

      case "executeTask":
        return await this.handleTask(message.task, message.repoPath);

      case "validate":
        return await this.handleValidate(message.planId);

      case "apply":
        return await this.handleApply(message.planId);

      default:
        return { error: "Unknown command" };
    }
  }

  private async handleIndex(repoPath: string) {
    try {
      const index = await this.indexer.indexDirectory(repoPath);
      return {
        type: "index-complete",
        symbolCount: index.symbols.size,
        fileCount: index.files.size,
      };
    } catch (error) {
      return { type: "error", message: error.message };
    }
  }

  private async handleTask(task: string, repoPath: string) {
    try {
      const plan = await this.agent.executeTask(task, repoPath);
      return {
        type: "plan-ready",
        plan,
      };
    } catch (error) {
      return { type: "error", message: error.message };
    }
  }

  private async handleValidate(planId: string) {
    try {
      const results = await this.validator.validate(planId);
      return {
        type: "validation-complete",
        results,
      };
    } catch (error) {
      return { type: "error", message: error.message };
    }
  }

  private async handleApply(planId: string) {
    try {
      await this.applier.apply(planId);
      return {
        type: "apply-complete",
      };
    } catch (error) {
      return { type: "error", message: error.message };
    }
  }
}
```

### 2. Core Logic (`src/core/`)

**Purpose**: Reusable business logic for indexing, agent execution, validation, and applying changes. These modules don't know about VS Code - they work with file paths and data structures.

#### Indexer (`src/core/indexer/`)

**Key Files**:

- `parser.ts` - Parse TypeScript files using TS Compiler API
- `indexer.ts` - Build searchable index of symbols
- `searcher.ts` - Query interface for the agent

**Data Structures**:

```typescript
// src/core/indexer/types.ts
export interface CodeIndex {
  files: Map<string, FileInfo>;
  symbols: Map<string, SymbolInfo>;
  callGraph: Map<string, string[]>;
}

export interface FileInfo {
  path: string;
  symbols: SymbolInfo[];
  imports: string[];
  exports: string[];
}

export interface SymbolInfo {
  name: string;
  kind: "function" | "class" | "interface" | "type" | "variable";
  location: Location;
  signature?: string;
  references: Location[];
}

export interface Location {
  file: string;
  line: number;
  character: number;
}
```

**Parser Implementation**:

```typescript
// src/core/indexer/parser.ts
import * as ts from "typescript";
import * as fs from "fs";

export class TypeScriptParser {
  parseFile(filePath: string): FileInfo {
    const sourceCode = fs.readFileSync(filePath, "utf-8");
    const sourceFile = ts.createSourceFile(
      filePath,
      sourceCode,
      ts.ScriptTarget.Latest,
      true
    );

    const symbols: SymbolInfo[] = [];
    const imports: string[] = [];
    const exports: string[] = [];

    const visit = (node: ts.Node) => {
      // Extract function declarations
      if (ts.isFunctionDeclaration(node) && node.name) {
        const { line, character } = sourceFile.getLineAndCharacterOfPosition(
          node.getStart()
        );
        symbols.push({
          name: node.name.getText(sourceFile),
          kind: "function",
          location: { file: filePath, line, character },
          signature: node.getText(sourceFile).split("{")[0].trim(),
          references: [],
        });
      }

      // Extract class declarations
      if (ts.isClassDeclaration(node) && node.name) {
        const { line, character } = sourceFile.getLineAndCharacterOfPosition(
          node.getStart()
        );
        symbols.push({
          name: node.name.getText(sourceFile),
          kind: "class",
          location: { file: filePath, line, character },
          references: [],
        });
      }

      // Extract imports
      if (ts.isImportDeclaration(node)) {
        const moduleSpecifier = node.moduleSpecifier;
        if (ts.isStringLiteral(moduleSpecifier)) {
          imports.push(moduleSpecifier.text);
        }
      }

      ts.forEachChild(node, visit);
    };

    visit(sourceFile);

    return { path: filePath, symbols, imports, exports };
  }
}
```

**Indexer Implementation**:

```typescript
// src/core/indexer/indexer.ts
import * as path from "path";
import * as fs from "fs";
import { TypeScriptParser } from "./parser";
import { CodeIndex, FileInfo } from "./types";

export class Indexer {
  private parser: TypeScriptParser;
  private index: CodeIndex;

  constructor() {
    this.parser = new TypeScriptParser();
    this.index = {
      files: new Map(),
      symbols: new Map(),
      callGraph: new Map(),
    };
  }

  async indexDirectory(dirPath: string): Promise<CodeIndex> {
    this.index = {
      files: new Map(),
      symbols: new Map(),
      callGraph: new Map(),
    };

    await this.walkDirectory(dirPath);
    return this.index;
  }

  private async walkDirectory(dirPath: string) {
    const entries = fs.readdirSync(dirPath, { withFileTypes: true });

    for (const entry of entries) {
      const fullPath = path.join(dirPath, entry.name);

      // Skip node_modules and hidden directories
      if (entry.name === "node_modules" || entry.name.startsWith(".")) {
        continue;
      }

      if (entry.isDirectory()) {
        await this.walkDirectory(fullPath);
      } else if (entry.name.endsWith(".ts") || entry.name.endsWith(".tsx")) {
        const fileInfo = this.parser.parseFile(fullPath);
        this.index.files.set(fullPath, fileInfo);

        // Add symbols to index
        fileInfo.symbols.forEach((symbol) => {
          const key = `${symbol.name}:${symbol.kind}`;
          this.index.symbols.set(key, symbol);
        });
      }
    }
  }

  getIndex(): CodeIndex {
    return this.index;
  }
}
```

#### Agent (`src/core/agent/`)

**Key Files**:

- `executor.ts` - Main agent loop using Claude API
- `tools.ts` - Tool definitions for Claude
- `toolExecutor.ts` - Executes tools and returns results

**Tool Definitions**:

```typescript
// src/core/agent/tools.ts
import Anthropic from "@anthropic-ai/sdk";

export const tools: Anthropic.Tool[] = [
  {
    name: "search_codebase",
    description:
      "Search the indexed codebase for functions, classes, types, or variables by name",
    input_schema: {
      type: "object",
      properties: {
        query: {
          type: "string",
          description:
            'The name to search for (e.g., "getUserData", "UserService")',
        },
        kind: {
          type: "string",
          enum: ["function", "class", "interface", "type", "variable", "all"],
          description: "The kind of symbol to search for",
        },
      },
      required: ["query"],
    },
  },
  {
    name: "read_file",
    description: "Read the complete contents of a source file",
    input_schema: {
      type: "object",
      properties: {
        path: {
          type: "string",
          description: "Absolute or relative path to the file from repo root",
        },
      },
      required: ["path"],
    },
  },
  {
    name: "get_symbol_references",
    description:
      "Find all locations where a symbol (function, class, etc.) is referenced",
    input_schema: {
      type: "object",
      properties: {
        symbolName: {
          type: "string",
          description: "Name of the symbol to find references for",
        },
      },
      required: ["symbolName"],
    },
  },
  {
    name: "propose_change",
    description:
      "Propose a code change to a specific file. This will be shown to the user for approval.",
    input_schema: {
      type: "object",
      properties: {
        file: {
          type: "string",
          description: "Path to the file to modify",
        },
        original: {
          type: "string",
          description:
            "The exact original code snippet to replace (must match exactly)",
        },
        modified: {
          type: "string",
          description: "The new code to replace it with",
        },
        reasoning: {
          type: "string",
          description:
            "Detailed explanation of why this change is needed and what it does",
        },
      },
      required: ["file", "original", "modified", "reasoning"],
    },
  },
];
```

**Agent Executor**:

```typescript
// src/core/agent/executor.ts
import Anthropic from "@anthropic-ai/sdk";
import { tools } from "./tools";
import { ToolExecutor } from "./toolExecutor";
import { Indexer } from "../indexer/indexer";

export interface Plan {
  id: string;
  steps: string[];
  changes: ProposedChange[];
  status: "pending" | "validated" | "applied";
}

export interface ProposedChange {
  file: string;
  original: string;
  modified: string;
  reasoning: string;
}

export class AgentExecutor {
  private client: Anthropic;
  private toolExecutor: ToolExecutor;
  private indexer: Indexer;

  constructor() {
    this.client = new Anthropic({
      apiKey: process.env.ANTHROPIC_API_KEY,
    });
    this.toolExecutor = new ToolExecutor();
    this.indexer = new Indexer();
  }

  async executeTask(task: string, repoPath: string): Promise<Plan> {
    // Index the repo first
    const index = await this.indexer.indexDirectory(repoPath);
    this.toolExecutor.setIndex(index);
    this.toolExecutor.setRepoPath(repoPath);

    const messages: Anthropic.MessageParam[] = [
      {
        role: "user",
        content: `You are a coding agent helping refactor a TypeScript codebase.

Codebase location: ${repoPath}
Task: ${task}

Please:
1. Use search_codebase to find relevant code
2. Use read_file to examine files in detail
3. Use propose_change to suggest modifications
4. Explain your reasoning for each change

Work step-by-step and propose all necessary changes.`,
      },
    ];

    const changes: ProposedChange[] = [];
    let continueLoop = true;

    while (continueLoop) {
      const response = await this.client.messages.create({
        model: "claude-sonnet-4-20250514",
        max_tokens: 4096,
        tools: tools,
        messages: messages,
      });

      // Add assistant response to messages
      messages.push({
        role: "assistant",
        content: response.content,
      });

      // Check if we need to execute tools
      const toolUseBlocks = response.content.filter(
        (block): block is Anthropic.ToolUseBlock => block.type === "tool_use"
      );

      if (toolUseBlocks.length === 0) {
        // No more tools to execute, we're done
        continueLoop = false;
        break;
      }

      // Execute all tools
      const toolResults: Anthropic.ToolResultBlockParam[] = [];

      for (const toolUse of toolUseBlocks) {
        const result = await this.toolExecutor.execute(
          toolUse.name,
          toolUse.input
        );

        // If it's a propose_change, save it
        if (toolUse.name === "propose_change") {
          changes.push(toolUse.input as ProposedChange);
        }

        toolResults.push({
          type: "tool_result",
          tool_use_id: toolUse.id,
          content: JSON.stringify(result),
        });
      }

      // Add tool results to messages
      messages.push({
        role: "user",
        content: toolResults,
      });

      // Check if we should continue (max 10 iterations)
      if (messages.length > 20) {
        continueLoop = false;
      }
    }

    // Extract steps from the conversation
    const steps = this.extractSteps(messages);

    return {
      id: this.generateId(),
      steps,
      changes,
      status: "pending",
    };
  }

  private extractSteps(messages: Anthropic.MessageParam[]): string[] {
    const steps: string[] = [];

    for (const message of messages) {
      if (message.role === "assistant" && Array.isArray(message.content)) {
        for (const block of message.content) {
          if (block.type === "text") {
            // Extract step-like text (lines starting with numbers or bullets)
            const lines = block.text.split("\n");
            for (const line of lines) {
              if (/^\d+\./.test(line) || /^[-*]/.test(line)) {
                steps.push(line.trim());
              }
            }
          }
        }
      }
    }

    return steps;
  }

  private generateId(): string {
    return `plan-${Date.now()}-${Math.random().toString(36).substr(2, 9)}`;
  }
}
```

**Tool Executor**:

```typescript
// src/core/agent/toolExecutor.ts
import * as fs from "fs";
import * as path from "path";
import { CodeIndex } from "../indexer/types";

export class ToolExecutor {
  private index: CodeIndex | null = null;
  private repoPath: string = "";

  setIndex(index: CodeIndex) {
    this.index = index;
  }

  setRepoPath(repoPath: string) {
    this.repoPath = repoPath;
  }

  async execute(toolName: string, input: any): Promise<any> {
    switch (toolName) {
      case "search_codebase":
        return this.searchCodebase(input.query, input.kind);

      case "read_file":
        return this.readFile(input.path);

      case "get_symbol_references":
        return this.getSymbolReferences(input.symbolName);

      case "propose_change":
        return { success: true, message: "Change proposed" };

      default:
        return { error: "Unknown tool" };
    }
  }

  private searchCodebase(query: string, kind?: string) {
    if (!this.index) {
      return { error: "Index not loaded" };
    }

    const results = [];

    for (const [key, symbol] of this.index.symbols) {
      if (symbol.name.toLowerCase().includes(query.toLowerCase())) {
        if (!kind || kind === "all" || symbol.kind === kind) {
          results.push({
            name: symbol.name,
            kind: symbol.kind,
            location: symbol.location,
            signature: symbol.signature,
          });
        }
      }
    }

    return { results, count: results.length };
  }

  private readFile(filePath: string) {
    try {
      const fullPath = path.isAbsolute(filePath)
        ? filePath
        : path.join(this.repoPath, filePath);

      const content = fs.readFileSync(fullPath, "utf-8");
      return { content, path: filePath };
    } catch (error) {
      return { error: `Could not read file: ${error.message}` };
    }
  }

  private getSymbolReferences(symbolName: string) {
    if (!this.index) {
      return { error: "Index not loaded" };
    }

    const symbol = Array.from(this.index.symbols.values()).find(
      (s) => s.name === symbolName
    );

    if (!symbol) {
      return { error: "Symbol not found" };
    }

    return {
      symbol: symbol.name,
      references: symbol.references,
    };
  }
}
```

#### Validator (`src/core/validator/`)

**Key Files**:

- `validator.ts` - Orchestrates validation
- `compiler.ts` - TypeScript compiler checks
- `tester.ts` - Docker-based test execution

**Validator Implementation**:

```typescript
// src/core/validator/validator.ts
import { TypeScriptCompiler } from "./compiler";
import { DockerTester } from "./tester";
import { Plan } from "../agent/executor";

export interface ValidationResult {
  compileErrors: string[];
  testResults: TestResult;
  passed: boolean;
}

export interface TestResult {
  passed: number;
  failed: number;
  output: string;
  exitCode: number;
}

export class Validator {
  private compiler: TypeScriptCompiler;
  private tester: DockerTester;

  constructor() {
    this.compiler = new TypeScriptCompiler();
    this.tester = new DockerTester();
  }

  async validate(planId: string): Promise<ValidationResult> {
    // TODO: Load plan from storage
    // For now, return mock results

    const compileErrors = await this.compiler.check("/tmp/plan-changes");
    const testResults = await this.tester.runTests("/tmp/plan-changes");

    return {
      compileErrors,
      testResults,
      passed: compileErrors.length === 0 && testResults.failed === 0,
    };
  }
}
```

#### Applier (`src/core/applier/`)

**Purpose**: Apply approved changes to workspace files.

```typescript
// src/core/applier/applier.ts
import * as fs from "fs";
import * as vscode from "vscode";

export class Applier {
  async apply(planId: string): Promise<void> {
    // TODO: Load plan and apply changes
    // This will write to workspace files
    vscode.window.showInformationMessage("Changes applied successfully!");
  }
}
```

### 3. Webview UI (`src/webview/`)

**Purpose**: React-based UI that runs inside VS Code webview panel.

**Key Components**:

- `App.tsx` - Main application component
- `TaskInput.tsx` - Task input form
- `PlanViewer.tsx` - Shows agent's plan and steps
- `DiffViewer.tsx` - Shows proposed code changes
- `ValidationPanel.tsx` - Shows validation results
- `ApprovalControls.tsx` - Approve/Reject buttons

**App Component**:

```typescript
// src/webview/App.tsx
import React, { useState, useEffect } from "react";
import { TaskInput } from "./components/TaskInput";
import { PlanViewer } from "./components/PlanViewer";
import { DiffViewer } from "./components/DiffViewer";
import { ValidationPanel } from "./components/ValidationPanel";
import { ApprovalControls } from "./components/ApprovalControls";

// VS Code API is available globally
declare const vscode: any;

export const App: React.FC = () => {
  const [plan, setPlan] = useState(null);
  const [validation, setValidation] = useState(null);
  const [status, setStatus] = useState("idle");

  useEffect(() => {
    // Listen for messages from extension
    window.addEventListener("message", (event) => {
      const message = event.data;

      switch (message.type) {
        case "plan-ready":
          setPlan(message.plan);
          setStatus("reviewing");
          break;

        case "validation-complete":
          setValidation(message.results);
          break;

        case "apply-complete":
          setStatus("applied");
          setPlan(null);
          break;

        case "error":
          alert(`Error: ${message.message}`);
          break;
      }
    });
  }, []);

  const handleTaskSubmit = (task: string) => {
    setStatus("processing");
    // Send message to extension
    vscode.postMessage({
      command: "executeTask",
      task,
      repoPath: "${workspaceFolder}", // Extension will fill this
    });
  };

  const handleValidate = () => {
    vscode.postMessage({
      command: "validate",
      planId: plan.id,
    });
  };

  const handleApprove = () => {
    vscode.postMessage({
      command: "apply",
      planId: plan.id,
    });
  };

  const handleReject = () => {
    setPlan(null);
    setValidation(null);
    setStatus("idle");
  };

  return (
    <div className="p-4 min-h-screen bg-[var(--vscode-editor-background)]">
      <h1 className="text-2xl font-bold mb-4 text-[var(--vscode-editor-foreground)]">
        TypeScript Refactor Agent
      </h1>

      {status === "idle" && <TaskInput onSubmit={handleTaskSubmit} />}

      {status === "processing" && (
        <div className="text-center py-8">
          <p className="text-[var(--vscode-editor-foreground)]">
            Agent is working on your task...
          </p>
        </div>
      )}

      {status === "reviewing" && plan && (
        <>
          <PlanViewer plan={plan} />
          <DiffViewer changes={plan.changes} />

          {!validation && (
            <button
              onClick={handleValidate}
              className="px-4 py-2 bg-blue-600 text-white rounded"
            >
              Validate Changes
            </button>
          )}

          {validation && (
            <>
              <ValidationPanel results={validation} />
              <ApprovalControls
                onApprove={handleApprove}
                onReject={handleReject}
                disabled={!validation.passed}
              />
            </>
          )}
        </>
      )}

      {status === "applied" && (
        <div className="text-center py-8">
          <p className="text-green-500 text-xl">
            ✓ Changes applied successfully!
          </p>
          <button
            onClick={() => setStatus("idle")}
            className="mt-4 px-4 py-2 bg-blue-600 text-white rounded"
          >
            Start New Task
          </button>
        </div>
      )}
    </div>
  );
};
```

**Task Input Component**:

```typescript
// src/webview/components/TaskInput.tsx
import React, { useState } from "react";

interface TaskInputProps {
  onSubmit: (task: string) => void;
}

export const TaskInput: React.FC<TaskInputProps> = ({ onSubmit }) => {
  const [task, setTask] = useState("");

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    if (task.trim()) {
      onSubmit(task);
      setTask("");
    }
  };

  return (
    <div className="mb-6">
      <label className="block text-sm font-medium mb-2 text-[var(--vscode-editor-foreground)]">
        What would you like to refactor?
      </label>
      <form onSubmit={handleSubmit} className="flex gap-2">
        <textarea
          value={task}
          onChange={(e) => setTask(e.target.value)}
          className="flex-1 p-3 rounded border border-[var(--vscode-input-border)] bg-[var(--vscode-input-background)] text-[var(--vscode-input-foreground)]"
          rows={3}
          placeholder="E.g., Add error handling to all API calls in the user service"
        />
        <button
          type="submit"
          className="px-6 py-2 bg-blue-600 text-white rounded hover:bg-blue-700 disabled:opacity-50"
          disabled={!task.trim()}
        >
          Execute
        </button>
      </form>
    </div>
  );
};
```

## Project Structure

```
typescript-refactor-agent/
├── src/
│   ├── extension/              # VS Code extension code
│   │   ├── extension.ts        # Main entry point
│   │   ├── webviewProvider.ts  # Webview management
│   │   └── messageHandler.ts   # Message routing
│   ├── core/                   # Reusable business logic
│   │   ├── indexer/
│   │   │   ├── parser.ts
│   │   │   ├── indexer.ts
│   │   │   ├── searcher.ts
│   │   │   └── types.ts
│   │   ├── agent/
│   │   │   ├── executor.ts
│   │   │   ├── tools.ts
│   │   │   └── toolExecutor.ts
│   │   ├── validator/
│   │   │   ├── validator.ts
│   │   │   ├── compiler.ts
│   │   │   └── tester.ts
│   │   └── applier/
│   │       └── applier.ts
│   └── webview/                # React UI
│       ├── App.tsx
│       ├── index.tsx
│       └── components/
│           ├── TaskInput.tsx
│           ├── PlanViewer.tsx
│           ├── DiffViewer.tsx
│           ├── ValidationPanel.tsx
│           └── ApprovalControls.tsx
├── test-repo/                  # Sample TS repo for testing
│   ├── src/
│   └── package.json
├── .vscode/
│   └── launch.json             # Debug configuration
├── package.json                # Extension manifest
├── tsconfig.json
├── webpack.config.js           # Bundle webview
├── Dockerfile
└── README.md
```

## Development Setup

### Prerequisites

```bash
node >= 18
npm >= 9
docker
VS Code
```

### Installation

```bash
# Clone and setup
git clone <your-repo>
cd typescript-refactor-agent
npm install

# Set up environment
cp .env.example .env
# Add ANTHROPIC_API_KEY to .env

# Build sample test repo
cd test-repo && npm install && cd ..
```

### Running in Development

```bash
# Terminal 1: Build extension
npm run watch

# Terminal 2: Build webview
cd src/webview && npm run watch

# Then press F5 in VS Code to launch Extension Development Host
```

### VS Code Launch Configuration

```json
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Run Extension",
      "type": "extensionHost",
      "request": "launch",
      "args": ["--extensionDevelopmentPath=${workspaceFolder}"],
      "outFiles": ["${workspaceFolder}/out/**/*.js"],
      "preLaunchTask": "${defaultBuildTask}"
    }
  ]
}
```

## Package.json (Extension Manifest)

```json
{
  "name": "typescript-refactor-agent",
  "displayName": "TypeScript Refactor Agent",
  "description": "AI-powered refactoring agent with human-in-the-loop approval",
  "version": "0.1.0",
  "engines": {
    "vscode": "^1.85.0"
  },
  "categories": ["Programming Languages", "Machine Learning"],
  "activationEvents": ["onLanguage:typescript", "onLanguage:typescriptreact"],
  "main": "./out/extension/extension.js",
  "contributes": {
    "commands": [
      {
        "command": "ts-refactor-agent.start",
        "title": "TS Refactor: Start Agent",
        "category": "TS Refactor"
      },
      {
        "command": "ts-refactor-agent.indexWorkspace",
        "title": "TS Refactor: Index Workspace",
        "category": "TS Refactor"
      }
    ],
    "configuration": {
      "title": "TypeScript Refactor Agent",
      "properties": {
        "tsRefactorAgent.anthropicApiKey": {
          "type": "string",
          "default": "",
          "description": "Anthropic API key for Claude"
        },
        "tsRefactorAgent.dockerEnabled": {
          "type": "boolean",
          "default": true,
          "description": "Enable Docker for test execution"
        }
      }
    }
  },
  "scripts": {
    "vscode:prepublish": "npm run compile",
    "compile": "tsc -p ./",
    "watch": "tsc -watch -p ./",
    "pretest": "npm run compile",
    "test": "node ./out/test/runTest.js",
    "package": "vsce package",
    "webview:build": "cd src/webview && npm run build",
    "webview:watch": "cd src/webview && npm run watch"
  },
  "devDependencies": {
    "@types/vscode": "^1.85.0",
    "@types/node": "^20.x",
    "@typescript-eslint/eslint-plugin": "^6.x",
    "@typescript-eslint/parser": "^6.x",
    "eslint": "^8.x",
    "typescript": "^5.3.0",
    "@vscode/test-electron": "^2.3.0",
    "vsce": "^2.15.0"
  },
  "dependencies": {
    "@anthropic-ai/sdk": "^0.32.1"
  }
}
```

## Development Phases

### Phase 1: Extension Setup + Indexing (Week 1)

**Tasks**:

- [ ] Set up VS Code extension boilerplate with `yo code`
- [ ] Create basic extension with command registration
- [ ] Implement TypeScript parser using Compiler API
- [ ] Build symbol indexer
- [ ] Test indexing on sample repo
- [ ] Create simple webview that shows indexed symbols

**Deliverable**: Extension that can index workspace and display results

### Phase 2: Agent Loop (Week 2)

**Tasks**:

- [ ] Integrate Claude API with tool use
- [ ] Implement all tool executors (search, read, propose)
- [ ] Build agent executor with message loop
- [ ] Test agent with simple single-file refactoring
- [ ] Add UI to display agent's plan

**Deliverable**: Agent can propose changes via webview

### Phase 3: Validation Pipeline (Week 3)

**Tasks**:

- [ ] Set up Docker for sandboxed execution
- [ ] Implement TypeScript compiler validation
- [ ] Build Docker test runner
- [ ] Create validation UI component
- [ ] Test with changes that should fail validation

**Deliverable**: Full validation pipeline with UI feedback

### Phase 4: Polish + Demo (Week 4)

**Tasks**:

- [ ] Build diff viewer with syntax highlighting
- [ ] Implement approval/rejection workflow
- [ ] Add loading states and error handling
- [ ] Create comprehensive test cases
- [ ] Record demo video
- [ ] Write documentation

**Deliverable**: Production-ready extension with demo

## Testing Strategy

### Unit Tests

```typescript
// src/core/indexer/__tests__/parser.test.ts
import { TypeScriptParser } from "../parser";

describe("TypeScriptParser", () => {
  it("should parse function declarations", () => {
    const parser = new TypeScriptParser();
    const result = parser.parseFile("./fixtures/sample.ts");
    expect(result.symbols.length).toBeGreaterThan(0);
  });
});
```

### Integration Tests

- Test full agent loop with mock Claude API
- Test validation pipeline with sample repos
- Test file application and rollback

### Manual Testing Checklist

- [ ] Index a 100+ file TypeScript repo
- [ ] Execute multi-file refactoring task
- [ ] Validate changes catch type errors
- [ ] Validate changes catch test failures
- [ ] Approve and apply changes successfully
- [ ] Reject changes and verify no files modified

## Demo Scenario

**Task**: "Add null checks to all database query functions"

**Flow**:

1. Open VS Code with TypeScript project
2. Press `Cmd+Shift+P` → "TS Refactor: Start Agent"
3. Panel opens on the side
4. Type task: "Add null checks to all database query functions"
5. Click "Execute"
6. Agent shows plan:
   - Step 1: Searching for database query functions...
   - Step 2: Found 8 functions in 4 files
   - Step 3: Analyzing each function...
   - Step 4: Proposing changes...
7. Diff viewer shows changes side-by-side
8. Click "Validate"
9. Validation panel shows:
   - ✅ TypeScript: No errors
   - ✅ Tests: 24/24 passing
10. Click "Approve"
11. Toast notification: "Changes applied!"
12. Files are updated in workspace

## Success Criteria

✅ Extension activates in VS Code  
✅ Can index workspace of 50+ TypeScript files  
✅ Agent can plan and propose multi-file refactorings  
✅ Validation catches type errors and test failures  
✅ Webview UI clearly shows diffs and reasoning  
✅ Approval workflow prevents accidental changes  
✅ Changes applied directly to workspace files  
✅ Demo video showing end-to-end flow

## Deployment

### Local Testing

```bash
# Press F5 in VS Code to launch Extension Development Host
# Test extension in new VS Code window
```

### Packaging

```bash
# Install vsce
npm install -g @vscode/vsce

# Package extension
vsce package

# This creates typescript-refactor-agent-0.1.0.vsix
```

### Publishing (Optional)

```bash
# Create publisher account at marketplace.visualstudio.com
# Get Personal Access Token
vsce publish

# Or install locally
code --install-extension typescript-refactor-agent-0.1.0.vsix
```

## Environment Variables

```bash
# .env
ANTHROPIC_API_KEY=your_api_key_here
DOCKER_ENABLED=true
```

Or configure in VS Code settings:

```json
{
  "tsRefactorAgent.anthropicApiKey": "your_key",
  "tsRefactorAgent.dockerEnabled": true
}
```

## Resources

- [VS Code Extension API](https://code.visualstudio.com/api)
- [VS Code Extension Samples](https://github.com/microsoft/vscode-extension-samples)
- [TypeScript Compiler API](https://github.com/microsoft/TypeScript/wiki/Using-the-Compiler-API)
- [Anthropic Tool Use Guide](https://docs.anthropic.com/claude/docs/tool-use)
- [Webview UI Toolkit](https://github.com/microsoft/vscode-webview-ui-toolkit)

## License

MIT

---

**Ready to build?** Start with Phase 1. Run `yo code` to generate the extension boilerplate, then implement the indexer. The extension will have direct access to workspace files, making the entire workflow seamless. Good luck! 🚀
