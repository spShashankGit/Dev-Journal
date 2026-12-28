# Model ai governance framework for generative ai singapore

Model AI Governance Framework for Agentic AI

The official document is available on the IMDA  
Source: https://www.imda.gov.sg/resources/press-releases-factsheets-and-speeches/updated-model-ai-governance-framework-for-agentic-ai&ved=2ahUKEwiJooa97faYAxXIYPEDHQAfAaUQFnoECCYQAQ&usg=AOvVaw277I7NiYVEzjFmy69ouDfH

The google trends showcase, this topic is picking up.
![Google Trend Showcasing MGF being searched on Google](google-trend-MGF.png)
https://trends.google.com/explore?q=model%2520ai%2520governance%2520framework%2520for%2520generative%2520ai%2520singapore&date=all&geo=Worldwide&gprop=web

## Key take away from the draft
1. Justify it. Would a fixed workflow do? If so, don't build an agent.
2. Name an owner, one accountable person, plus product and security contacts.
3. Rate the risk: data sensitivity, external access, read or write, reversibility, autonomy.
4. Bound it. Give it a unique identity and least-privilege, time-limited access, never more than the user it acts for.
5. Set checkpoints. Password resets run automatically; permission changes need a human.
6. Test task success, tool calls, policy compliance, prompt injection and failure cases, repeatedly.
7. Roll out in stages, with logging, alerts, a tested off switch and a manual fallback.
8. Review after any model, tool or prompt change.


## Ideas for the central agent repo
### Build one shared control layer that every agent must pass through:
1. Registry: no entry, no identity, no access
2. Identity: owner, purpose and expiry date for each agent
3. Gateway: approved tools and MCP servers only, with policy checks and rate limits
4. Observability: tamper-resistant logs and anomaly alerts
5. Kill switch: by agent, tool, model or whole agent family

## Governance ideas
### Control the interactions, not only the agents:
1. Delegation must never increase permissions.
2. Agents exchange structured messages and share limited memory.
3. Cap delegation depth, loops and spend.
4. Test agents together, including with one compromised.
