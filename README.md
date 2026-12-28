# Your AI agent works. But is it ready for the real world?

Fernbrook Bank has an AI agent that handles refunds. Everyone loves the demo. Then a customer called Sam asks for £5,000, and the agent is likely to pay.

In this hands on exercise you find out why, and what it takes to stop it. You build everything in your own AWS account with **Amazon Bedrock AgentCore**. **No coding is needed.** You upload one file and paste short commands.

## Start here

1. **Download the files.** Choose the green **Code** button at the top of this page, then **Download ZIP**, and unzip it. You don't need a GitHub account.
2. **Open the [step by step guide](fernbrook-hands-on-guide.md).** Keep it open here in your browser, so you can use the copy buttons.
3. **Clean up when you finish.** Follow the [cleanup steps](fernbrook-hands-on-guide.md#cleanup), so AWS doesn't keep charging you.

## What you need

| | |
|---|---|
| **AWS account** | Your own, with admin rights. Don't use an account that runs real work. |
| **Region** | us-east-1 or us-west-2 |
| **Time** | About 40 minutes for setup and Part 1. About 30 minutes more for Part 2, which is optional. |
| **Cost** | Estimated well under 1 USD if you clean up the same day. This is an estimate, not a guarantee. |

> **Before Part 2:** it asks to switch on CloudWatch Transaction Search. That setting covers your whole AWS account and region, and can add logging costs. You can say no and stop after Part 1.

## What is in here

| File | What it is for |
|---|---|
| [fernbrook-hands-on-guide.md](fernbrook-hands-on-guide.md) | The exercise, step by step, with commands to copy, a short code tour, fixes and cleanup |
| [fernbrook_setup.yaml](fernbrook_setup.yaml) | The setup file you upload to AWS. It builds the whole demo |
| [fernbrook.py](fernbrook.py) and [production_refund_agent.py](production_refund_agent.py) | The prototype and the production agent, to read during the code tour. You don't need to run them |
| [readiness-checklist.md](readiness-checklist.md) | Seven questions to ask about any AI agent before launch |
| [Fernbrook-AgentCore.pdf](Fernbrook-AgentCore.pdf) | A reference guide to the ideas behind the exercise, with diagrams, a word list and sources. Read it after the session, or look things up in it |
| [real-world-ai-agent-stories.md](real-world-ai-agent-stories.md) | Twelve true stories about AI agents and payments going wrong, with links to read more |

## What you will learn

- **Part 1: Stop the £5,000 refund.** Give the agent a safe place to run, only the tools it needs, a check on who is asking, and a limit it can't be talked out of.
- **Part 2: Would you trust it with customers?** See what the agent did, step by step, and test if what it told the customer was true.

> Prompts guide. Policies enforce. People still have to choose the right rules.

## Good to know

- Fernbrook Bank, Northpeak Services, the customers and the money are all fictional.
- AI answers vary, so your results may not match the guide word for word.
- This is a training exercise, not production code. It is not an official AWS product.
- AWS screens and prices change. Check the [Amazon Bedrock pricing page](https://aws.amazon.com/bedrock/pricing/) for current prices.
