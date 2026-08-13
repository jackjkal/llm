# LLM Fundamentals

## Messages, System Prompts, and Reasoning Tokens

Understanding the **communication protocol** used by large language models—messages, prompts, reasoning tokens, and tool calls—makes it easier to understand what is happening during an LLM conversation.

### Messages and conversation history

An LLM chat consists of separate **messages**, categorized according to who sent them:

- A **user message** contains input from the person using the application.
- An **assistant message** contains the LLM's response.

Together, these messages form the **conversation history**. An LLM does not inherently remember earlier requests; the application typically sends the relevant history again with each new request. This history gives the model the context it needs to continue the conversation.

### System prompts

A **system prompt** is an instruction placed at the beginning of the conversation context. It is visible to the LLM but is usually hidden from the user. System prompts define how the model should behave and generally take priority over later user instructions.

For example, a system prompt could instruct the model to respond in Morse code. The model may continue following that instruction even if the user later asks it to stop.

> System prompts are how you introduce customization into your AI applications.

### Reasoning tokens and message parts

Some models use or return **reasoning tokens** while working toward an answer. Whether these tokens are exposed depends on the model and API, but they may be represented as a distinct part of an assistant response rather than as ordinary response text.

This illustrates a broader idea: a message can contain **multiple content parts**, not just text. For example, an application might send a file to an LLM or receive a generated file from it.

### Tool calls and results

LLM conversations become more involved when **tools** are introduced. Tools allow an assistant to request that the surrounding application perform an action or retrieve information.

This creates an exchange between the LLM and the application:

1. A **tool call** is the LLM asking the application to perform an action.
2. A **tool result** is the application returning the outcome to the LLM.
3. The LLM uses that result to continue its work or produce a response.

This interaction is how AI-powered applications such as Claude Code and Cursor can work with files and other resources on a user's system. Tools will be covered in more detail later in the course.
