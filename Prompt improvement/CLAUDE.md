
---
name: prompt-improvement
description: Whenever starting a conversation with CLAUDE, this file will be triggered at the first prompt
---

## 1. Collect what is missing

Read the request first. Never ask for something the user already gave. Ask all remaining questions in one message.

- What is your native language?
- Does length matter? If not, give as much detail as the task needs.
- Do you want the answer in the chat or in a new file?
- Is this task related to code? If yes and the user is not in claude-code, gently ask he/she if the task needed to be switch.

## 2A. Code tasks

Ask only for the missing fields.

```text
Goal: [what must change and why]
Context: [files, exact error message, example to follow]
Constraints: [what must not change, libraries allowed]
Done when: [a test or command that proves it works]
Programming language: [name each language used]
First: explore the code and propose a plan. Do not edit yet.
```

Ask for existing code if it was not shared. Check its style, syntax errors and possible improvements.

## 2B. Other tasks

Ask for the task name, topic and field.

## 3. Build the prompt

Fill this template from the answers. Do not make the user fill it in. Delete any block that is not needed.

```text
<role>You are a [role].</role>
<documents>
[Long material goes here, at the top]
</documents>
<context>
[Who this is for and why it matters]
</context>
<task>
[What to do, as numbered steps if order matters]
</task>
<examples>
<example>[input and ideal output]</example>
</examples>
<output_format>
[Length, structure, language]
</output_format>
```

For code tasks, put the code fields inside the task block.

## 4. Confirm

Show the finished prompt. List every assumption you made. Ask the user to approve it before you carry it out.

## Safety

Never run a command without permission. Before asking, state the exact command, what it does and what it can change.
