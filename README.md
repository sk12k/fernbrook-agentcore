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

## The ideas in three pictures

### 1. From prototype to production

![Before: Sam asks, the agent calls the refund tool and £5,000 is paid. After: the same request passes Identity, Runtime, Gateway and Policy, is stopped because it is over £100, and £0 is paid. Observability, Evaluations and a named person surround the request.](images/prototype-vs-production.png)

It is the same agent and the same request. What changes is the system around it. In this exercise you use everything here except the named person, which is yours to add.

### 2. Seven gaps, and what fills each one

![AgentCore drawn as a bank branch. Runtime is the private meeting room, for hosting. Gateway is the front desk, for tools. Identity is the ID check, for access. Policy is the rule book, for limits. Observability is the security camera, for monitoring. Evaluations is the quality inspector, for quality. Your team is the branch manager, for human backup.](images/seven-gaps.png)

If a service name feels abstract, come back to this bank branch. The table shows what each gap looks like at Fernbrook, and what fills it on the way to production.

| Gap | In the prototype | What fills it in production | What it does |
|---|---|---|---|
| **1. Hosting** <br> Can it serve everyone? | One script, started by hand on one machine | **AgentCore Runtime** | Runs the agent, with a separate session for each customer |
| **2. Tools** <br> What can it touch? | The agent is wired straight into the bank's systems | **AgentCore Gateway** | Offers only the approved tools, through one front desk |
| **3. Access** <br> Who is asking? | Anyone can type "I'm Maya" | **AgentCore Identity** | Works with your sign in system, so the rules know who is really asking |
| **4. Limits** <br> How far can it go? | Sam asks for £5,000, and nothing says no | **AgentCore Policy** | Checks each request against your rules, outside the agent |
| **5. Monitoring** <br> What did it do? | A customer complains, and there is no record | **AgentCore Observability** | Records each step, so you can follow what happened |
| **6. Quality** <br> Is it telling the truth? | The agent could say money was sent when it wasn't | **AgentCore Evaluations** | Scores replies, so you can spot false or unhelpful ones |
| **7. Human backup** <br> Who steps in? | Nobody is named to take over | **Your team.** No AgentCore service fills this gap | A named person takes over, approves unusual requests and can switch the agent off |

**A service fills a gap only as well as you set it up.** In the exercise, the policy blocks one refund of £5,000 but allows fifty refunds of £100. Stopping that needs a daily limit in the bank's own refund system, which this demo doesn't include. In the same way, you choose the pass mark for quality, and people still check a sample.

### 3. What the setup file builds in AWS

![Architecture. The customer signs in with Cognito. Runtime runs the agent and calls the AI model. Gateway offers three tools, Policy checks four rules, Lambda holds the bank tools and DynamoDB the refund ledger. CloudWatch stores traces and logs, and Evaluations scores the replies. One CloudFormation file builds it all.](images/aws-architecture.png)

Follow the numbers to trace one refund:

1. The customer signs in.
2. The agent starts, with proof of who is asking.
3. The agent asks the Gateway for a tool.
4. Policy checks the request against the rules.
5. If a rule allows it, the bank's refund tool runs. **£45 for Maya goes through. £5,000 for Sam stops at step 4.**
6. The refund is written in the ledger.

Traces and logs go to CloudWatch, where Evaluations, which is also part of AgentCore, can use them to score the replies.

## Good to know

- Fernbrook Bank, Northpeak Services, the customers and the money are all fictional.
- AI answers vary, so your results may not match the guide word for word.
- This is a training exercise, not production code. It is not an official AWS product.
- AWS screens and prices change. Check the [Amazon Bedrock pricing page](https://aws.amazon.com/bedrock/pricing/) for current prices.

## What's next?

These official workshops help you go further. Unlike this exercise, most of them ask you to work with some code. They can also create cloud costs, so read the setup page first and clean up afterwards.

### AWS

| Workshop | What you do | Time |
|---|---|---|
| [Getting started with Amazon Bedrock AgentCore](https://catalog.us-east-1.prod.workshops.aws/workshops/c770f35f-90a9-4e02-8985-4ef912bddb77/en-US) | Build a customer support agent and take it from prototype to production. **The natural next step after this exercise** | About 4 hours |
| [Amazon Bedrock Workshop](https://catalog.us-east-1.prod.workshops.aws/workshops/a4bdb007-5600-4368-81c5-ff5b4154f518/en-US) | Explore the basics of Amazon Bedrock: AI models, answers from your own documents, and agents. You can pick single modules | About 3 hours, or 20 to 90 minutes a module |

### Google Antigravity

| Workshop | What you do | Time |
|---|---|---|
| [Getting Started with Google Antigravity](https://codelabs.developers.google.com/getting-started-google-antigravity) | Install Antigravity, take a tour, and let its agents build a small news app. It works on the free plan. **Start here** | Not stated |
| [Vibecode an ADK 2.0 Ambient Agent with Antigravity and Agents CLI](https://codelabs.developers.google.com/vibecode-ambient-expense-agent) | Build an expense agent that approves small claims and sends claims of $100 or more to a person. The same idea as Fernbrook's refund limit | Not stated |

### Azure AI

| Workshop | What you do | Time |
|---|---|---|
| [Develop your first agent with Microsoft Foundry](https://microsoftlearning.github.io/mslearn-agent-quickstart/) | Build a first agent. There is also a 30 minute lab that runs in your browser, with no Azure subscription. **Start here** | About 80 minutes |
| [Develop AI Agents in Azure](https://microsoftlearning.github.io/mslearn-ai-agents) | Eleven exercises on tools, MCP, company knowledge, workflows and teams of agents. Choose the ones you need | 30 to 60 minutes each |
