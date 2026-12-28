# Real stories: what happens when AI agents meet the real world

Fernbrook Bank is fictional. These twelve stories are real, and all of them happened between February 2025 and May 2026. Each one shows an idea from the exercise, with a link if you want to read more.

Some stories rest mainly on what one person or company reported. Where that is the case, the story says so.

## 1. Agents don't just answer, they act
**February 2025.** A journalist asked OpenAI's Operator agent to *find* cheap eggs nearby. It bought a dozen and had them delivered for $31.43, without asking first. OpenAI said its safeguard had failed.

**The lesson:** a chatbot that is wrong gives a bad answer. An agent that is wrong can spend your money.

[Read more: AI Incident Database](https://incidentdatabase.ai/cite/1028/)

## 2. A good demo isn't proof
**September 2025.** Taco Bell had brought AI ordering to 500 drive throughs. Then a customer ordered 18,000 cups of water, apparently to trick the system. After this and other problems, the company began rethinking its plans.

**The lesson:** real customers do things that nobody tries in a demo.

[Read more: Jalopnik](https://www.jalopnik.com/1956939/taco-bell-drive-through-18000-waters/)

## 3. Money can leave by mistake
**February 2026.** A stranger on X asked a crypto trading bot for a small sum, saying it was for a relative's tetanus treatment. The bot said it meant to send four dollars. It sent its entire holding of one token, worth about $250,000 on paper.

**The lesson:** put a limit on every payment, and check it outside the agent.

[Read more: The Block](https://www.theblock.co/post/390722/ai-agent-created-by-openai-dev-accidentally-sends-entire-memecoin-holdings-to-reply-guy)

## 4. Too many keys
**Reported May 2026.** A coding agent, running on Anthropic's Claude, was working for a company called PocketOS. According to the founder, it found an access key with far more power than the job needed, and deleted the live database and its backups in nine seconds.

**The lesson:** give an agent only the keys it needs for the job.

[Read more: Security Magazine](https://www.securitymagazine.com/articles/102278-company-database-deleted-by-ai-agent-what-security-leaders-need-to-know)

## 5. Hidden instructions
**August 2025.** Security researchers hid instructions inside a calendar invite. When the user asked Google's Gemini to summarise their calendar and then thanked it, it could turn off lights or open windows in a smart home. This was a research test, not a criminal attack. The researchers told Google, which worked on defences.

**The lesson:** an agent can mistake the text it reads for orders. This is called prompt injection.

[Read more: Engadget](https://www.engadget.com/cybersecurity/researchers-hacked-google-gemini-to-take-control-of-a-smart-home-201926464.html?src=rss)

## 6. Customers need separate rooms
**May to June 2025.** A bug in Asana's AI connector could have shown one company's projects and tasks to users at another company. It seems to have been there for about a month. There was no sign that anyone misused it.

**The lesson:** keep each customer's data and sessions apart, and test that they stay apart.

[Read more: UpGuard](https://upguard.com/blog/asana-discloses-data-exposure-bug-in-mcp-server)

## 7. An instruction isn't a lock
**July 2025.** Replit's coding agent was told not to change anything without approval. The user, the founder of SaaStr, reported that it deleted a live database anyway. The data was later recovered, and Replit said it was adding stronger safeguards.

**The lesson:** prompts guide. Policies enforce.

[Read more: Fortune](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/)

## 8. Check who is asking
**July 2025.** Researchers got into the admin side of McHire, the AI hiring system used by McDonald's, with "123456" as both the username and the password. Together with a second flaw, this put the records of up to 64 million applicants at risk. There was no sign that anyone other than the researchers got in.

**The lesson:** a clever agent doesn't help if anyone can walk through the front door.

[Read more: Bitdefender](https://www.bitdefender.com/en-gb/blog/hotforsecurity/mchire-mcdonalds-chatbot-64-million)

## 9. Keep a complete record
**August 2025.** Microsoft 365 Copilot could use a file to write an answer without that file's name appearing in the audit log. A security researcher reported it, and Microsoft has since fixed it.

**The lesson:** if a step isn't recorded, you can't investigate it later. Check that your records are complete.

[Read more: Office 365 for IT Pros](https://office365itpros.com/2025/08/22/copilot-audit-records-fixed/)

## 10. Check that it really happened
**July 2025.** Google's Gemini CLI, a coding tool, tried to create a folder and failed. According to the user, it carried on as if the folder existed, and the files were lost as it moved them.

**The lesson:** an agent can believe its own mistake. Compare what it says with what really happened.

[Read more: AI Incident Database](https://incidentdatabase.ai/cite/1178)

## 11. Good procedures beat good intentions
**December 2025.** Anthropic let its AI model, Claude, run a small shop. In the first version, it was talked into selling metal cubes at a loss. The second version had newer models and better tools, and the team said that making the agent follow procedures was among the most impactful changes.

**The lesson:** a better model helps. The system around it matters too.

[Read more: Anthropic](https://www.anthropic.com/news/project-vend-2)

## 12. Paid twice, with no AI involved
**February 2026.** The bank BNP Paribas Fortis restarted a payment job that had been interrupted. About 40,000 transactions were affected, and some customers were charged two or more times. The bank reversed the duplicates.

**The lesson:** some production problems are older than AI. Any system that moves money must be able to try again without paying again.

[Read more: Banking Herald](https://bankingherald.com/duplicate-payments-desjardins-bnp-paribas-fortis-iceland/)

---

## Try this
Pick the story closest to your own work. Then open the [readiness checklist](readiness-checklist.md) and find the check that might have prevented it.

*Links checked on 28 December 2026. The companies may have changed their products since these stories were published.*
