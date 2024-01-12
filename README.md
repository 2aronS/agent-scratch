```markdown
# agent-scratch

Build LLM ReAct Agent framework from scratch in Python

```
npm install agent-scratch
```

```typescript
import { Agent } from 'agent-scratch';

const agent = new Agent({
  model: 'gpt-4',
  apiKey: process.env.OPENAI_API_KEY,
  tools: [
    {
      name: 'search',
      description: 'Search the web',
      execute: async (query: string) => {
        return `Results for: ${query}`;
      }
    }
  ]
});

const result = await agent.run('What is the weather in SF?');
console.log(result);
```

## notes

ReAct loop: Reason -> Act -> Observe, repeat until done.

Agent maintains conversation history, parses tool calls from LLM output, executes tools, feeds results back.

Prompt structure:
- System: defines tools and response format
- User: task description
- Assistant: reasoning + tool calls (JSON)
- Tool: execution results

Stop conditions: explicit "DONE" token or max iterations (default 10).

Tool schema uses JSON for simplicity. LLM outputs structured tool calls, parser extracts name + args.

```typescript
// Custom tool with validation
const calculator = {
  name: 'calc',
  description: 'Evaluate math expression',
  schema: {
    expression: 'string'
  },
  execute: async ({ expression }: { expression: string }) => {
    try {
      return eval(expression).toString();
    } catch (e) {
      return `Error: ${e.message}`;
    }
  }
};

const agent = new Agent({
  model: 'gpt-4',
  tools: [calculator],
  maxIterations: 5,
  verbose: true
});

// Stream intermediate steps
agent.onStep((step) => {
  console.log(`[${step.type}]`, step.content);
});

await agent.run('Calculate (123 + 456) * 2');

// Access full trace
console.log(agent.getTrace());
```

MIT
```

<!-- small -->
