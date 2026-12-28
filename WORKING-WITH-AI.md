# Working with AI in this course

AI coding helpers can write a lot of Java, some of it wrong. This page is about using one on a real app without losing the skill you came for, or the gate's money. You don't need any AI tool to finish the course, and you never need to pay for one.

It's about AI helping you *write* Box Office. AI *inside* the app, answering the gate staff, is Days 125 to 127.

New to these tools? Part 1's [Working With AI](https://github.com/sagebeme/100-java-basics-advance/blob/master/WORKING_WITH_AI.md) covers the basics: trying first, and which questions teach you something.

## Days 101 to 129: you write it

Write each day's TODOs yourself. They're the course, and a helper that fills them in has done the learning for you. Ask it for these instead:

- **An explanation:** "Explain this failure line by line. Don't fix it." Paste the test, your code and the error.
- **A hint:** "`aTicketWorksOnlyOnce` fails. Give me one hint, not the answer."
- **A review:** "My tests pass. What did I miss? List it, and let me fix it."

Try the day's "When you're stuck" section first. Turn off suggestions that finish your code as you type.

## Day 130: a helper may write code

[One feature of your own](day-130-box-office-1-0/README.md#one-feature-of-your-own) is where a helper that writes code fits. You're in charge of it, so work in this order:

1. **Write the plan first.** What changes, what doesn't, and in which order.
2. **Agree what "done" means,** in one line someone at the gate would understand.
3. **Tests before code.** Write them yourself, or read every one the helper wrote. Watch them fail.
4. **Take small changes.** One class and its test, not the whole feature.
5. **Read every line of the diff** (`git diff`, the list of lines added and removed). Did it touch a file you didn't agree on?
6. **Run all the tests, then commit,** before you ask for the next step. A bad step is then easy to undo.
7. **Throw away what you can't explain.** Ask once or twice. If it's still a mystery, it doesn't go in.

Day 130 has [a worked example](day-130-box-office-1-0/README.md#building-it-with-an-ai-helper), with a change to check that has mistakes in it. The same steps work with no AI at all.

## Where a mistake costs money

A bug in these four places charges someone twice, or lets the wrong person in. Change them only with a test that fails first (habit 5 in [How we write code](CODING-RULES.md)), and read the change twice:

- **Payments:** M-Pesa requests, callbacks and orders (Day 122)
- **Selling the last ticket:** capacity checks, on the gate and the server (Days 118 and 120)
- **Sync:** the outbox and the other gate's sales (Days 116 and 117)
- **Check-in:** one ticket, one person (Day 110)

## Never paste these, or leave them where a tool can read them

- **Keys:** Daraja (M-Pesa), Africa's Talking (SMS), Anthropic, and `BOXOFFICE_ADMIN_KEY`
- **Signing keys and certificates:** `.pfx` and `.p12` files, and their passwords (Day 129)
- **A real `gate.db`:** it holds guests' names and phone numbers, and the gate's own login token
- **Real names and phone numbers,** in a guest list, a log or a screenshot. Use Wanjiku and `0700000000`.

A helper that works in your project folder may open any file in it. `.gitignore` keeps a file out of Git, not away from the helper. Keep real keys and real data in another folder, and practise with a made-up `gate.db`. If a key does get out, cancel it and make a new one.

## The tools

Checked on 29 December 2026. Plans change, so read the linked page before you choose.

| Tool | What it is | Free or paid |
|---|---|---|
| A chat app: [ChatGPT](https://chatgpt.com/pricing/), [Claude](https://claude.com/pricing), [Gemini](https://gemini.google/subscriptions/) | You paste in code and questions. **Enough for everything here.** | Free versions, with limits |
| [GitHub Copilot](https://docs.github.com/en/copilot/get-started/plans) | A helper inside your editor | Limited free version; a free plan for verified students; paid plans |
| [OpenCode](https://opencode.ai/docs/) | An open source helper that works on your files | The tool is free. You connect it to a model you choose, and many cost money. It can also use [a model running on your own computer](https://opencode.ai/docs/providers/) |
| [Codex](https://learn.chatgpt.com/docs/pricing) | OpenAI's helper that works on your files | Included with free ChatGPT, says its [help page](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan). The pricing page lists only the desktop app under Free |
| [Claude Code](https://code.claude.com/docs/en/setup) | Anthropic's helper that works on your files | Paid: a paid Claude plan, or a Console account |

## This repo asks AI tools to be tutors

[AGENTS.md](AGENTS.md) tells a helper to give hints on the day exercises, stay out of `solution/`, and write code only for your Day 130 feature. The documentation of [Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [Copilot](https://docs.github.com/en/copilot/how-tos/configure-custom-instructions/add-repository-instructions) and [OpenCode](https://opencode.ai/docs/instructions/) says they read a file with that name. [Claude Code](https://code.claude.com/docs/en/memory) gets it through `CLAUDE.md`. Not tested: how well each one obeys it.

It's a request, not a lock. A tool may forget it or ignore it, and a chat app never sees it unless you paste it in. You decide whether you learn.
