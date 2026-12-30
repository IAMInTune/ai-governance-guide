                  # AI governance guide

How to let people use AI, get value from it and stay in control. Written for any size of company, in plain language.

AI is probably already in your company. Verizon's 2026 report found that [regular AI use jumped from 15% to 45% of employees in one year](https://www.verizon.com/about/news/breach-industry-wide-dbir-finds), and it warns about tools nobody approved. A ban pushes that use out of sight. A clear yes, with limits, brings it back.

| Step | Question | What you leave with |
| --- | --- | --- |
| 1. Own it | Who decides? | Named owners |
| 2. Find it | Where are we using AI? | An AI inventory |
| 3. Set rules | What can people do today? | A one-page use policy |
| 4. Rank it | Who could this hurt, and how badly? | A risk level for each use |
| 5. Control it | What must be true before launch? | Safeguards, tests and a sign-off |
| 6. Watch it | Is it still working as intended? | Monitoring and a way to turn it off |

**Ready to start?** Copy the [AI use case review](AI_USE_CASE_REVIEW.md).

## 1. Own it

| Role | Responsibility |
| --- | --- |
| Executive sponsor | Sets how much risk is acceptable and settles disagreements |
| AI review group | Security, privacy, legal, product and HR. Reviews higher-risk uses. |
| Use case owner | Answers for one AI use from idea to shutdown |
| Everyone | Follows the use policy and speaks up when something looks wrong |

Keep the group small and meet often. A committee that meets quarterly becomes a reason to go around it.

## 2. Find it

Look for four kinds of AI:

- **Tools people use:** chat assistants, coding helpers and meeting note takers
- **AI inside software you already own:** features a vendor switched on
- **AI you build:** models and features in your own product
- **Agents:** AI that can take actions in other systems

Check expense reports, single sign-on, browser add-ons and network logs. Then ask people, and promise nobody gets in trouble for answering.

For each one, record the owner, purpose, data used, people affected, vendor or model, risk level and next review date.

## 3. Set rules

A policy people can remember works better than one they have to look up.

| Go ahead | Ask first | Don't |
| --- | --- | --- |
| Draft, summarize and brainstorm in approved tools | Use customer, health or employee data | Put secrets, passwords or customer data in unapproved tools |
| Write code that a person reviews | Connect AI to company systems | Let AI alone decide on hiring, firing, pay, credit or care |
| Learn a topic, then check the facts | Put AI in front of customers | Present AI output as checked when it wasn't |

Three rules cover most situations:

1. Use approved tools for company data.
2. You own what you send, even if AI wrote it.
3. If it affects someone's job, money, health or rights, a person decides.

## 4. Rank it

Answer from the top. The first yes sets the level.

| Level | Yes to any of these | What happens |
| --- | --- | --- |
| **Not allowed** | It manipulates people, scores them socially or is banned by law | Stop |
| **High** | It helps decide on jobs, credit, housing, schooling, insurance or care. It takes actions that are hard to undo. | Full review, impact assessment and executive sign-off |
| **Medium** | It talks to customers or uses personal or confidential data | Review group approves |
| **Low** | Internal help, with no sensitive data and a person checking | Use policy applies |

Rank the **use**, not the tool. The same chat assistant is low risk for a lunch menu and high risk for screening job applicants.

## 5. Control it

| Risk | What it looks like | What helps |
| --- | --- | --- |
| Wrong answers | A confident reply that isn't true | Show sources, test with real questions and have a person check |
| Data leaks | Private data in a prompt, an answer or a vendor's training set | Approved tools, training turned off and access limits that match the user |
| Prompt injection | Hidden instructions in an email or web page that the AI follows | Treat outside content as untrusted and limit what the AI can do |
| Too much power | An agent deletes, sends or buys something | Least access, spending limits and approval for big actions |
| Unfair results | One group gets worse outcomes | Test results by group before launch and after |
| Vendor changes | A model update changes behavior overnight | Keep a test set and rerun it after every change |

The [OWASP Top 10 for LLM Applications](https://genai.owasp.org/top-10-for-llm-applications-2026/) covers the technical risks in more depth.

### Extra care for agents

An agent acts, so treat it like a new employee with a lot of energy and no judgment.

- Give it its own identity, never a person's login.
- Give it only the access its task needs.
- Require a person's approval to pay, delete, publish or send outside the company.
- Log every action, so you can see what it did and why.
- Test the off switch before launch.

### People in the loop

"A person reviews it" only works if that person has time, knows what wrong looks like and can say no. Track how often people overrule the AI. If the answer is never, they may have stopped checking.

## 6. Watch it

| Measure | Why it helps |
| --- | --- |
| AI uses in the inventory with an owner | Shows whether you know what you have |
| High-risk uses with a current review | Shows coverage where it counts |
| How often people overrule the AI | Shows whether human review is real |
| Unapproved tools found | Shows whether the approved ones meet the need |
| Days from request to decision | Shows whether you're slowing the business |

### When something goes wrong

1. **Pause it.** Turn off the feature or remove its access.
2. **Save the evidence.** Keep prompts, answers, logs and the model version.
3. **Find who was affected** and what they were told or given.
4. **Tell the right people.** Bring in legal and privacy early.
5. **Fix and retest** before you turn it back on.
6. **Share the lesson** and update the inventory.

## Laws to know

Checked December 29, 2026. This area changes quickly, so confirm dates with counsel.

| Law | What it covers | Timing |
| --- | --- | --- |
| [EU AI Act](https://eur-lex.europa.eu/eli/reg/2024/1689/oj), [amended in 2026](https://eur-lex.europa.eu/eli/reg/2026/1744/oj) | Bans some uses, with duties based on risk | Bans since February 2025. Transparency rules since August 2026. Listed high-risk uses from December 2027. |
| Colorado SB 26-189 | Automated tools used in major decisions about people | Takes effect January 1, 2027. A court order currently limits state enforcement. |
| [California automated decision rules](https://cppa.ca.gov/announcements/2025/20250923.html) | Notice, opt-out and access for major decisions | Comply by January 1, 2027 |
| Illinois HB 3773 | AI in employment decisions | Since January 1, 2026 |
| Texas HB 149 | Bans certain harmful AI uses | Since January 1, 2026 |

Older laws still apply. Privacy, discrimination and consumer protection rules don't have an exception for AI.

## Pick a framework

| Framework | Use it to |
| --- | --- |
| [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) | Organize the program. Free and voluntary. |
| [ISO/IEC 42001](https://www.iso.org/insights/iso-42001-explained) | Get certified and show customers proof |
| ISO/IEC 42005 | Run an impact assessment |

**A note on names:** in December 2026 NIST released a draft of version 2.0 called the *Super Intelligence Risk Management Framework*. It keeps the same four functions: Govern, Map, Measure and Manage. Version 1.0 is still the final version, and comments on the draft are open until February 8, 2027.

## Start in 90 days

| When | Do this |
| --- | --- |
| Days 1 to 30 | Name owners. Publish the one-page policy. Approve at least one good tool. |
| Days 31 to 60 | Build the inventory. Rank every use. Pause anything not allowed. |
| Days 61 to 90 | Review high-risk uses. Practice an AI incident. Report the five measures. |

## Mistakes to avoid

- Writing a 30-page policy before giving people a safe tool
- Reviewing the AI you build and forgetting the AI you buy
- Approving a use once and never looking again
- Treating AI as only a security problem, when fairness and accuracy matter too

## Related work

- [Third-party risk framework](https://github.com/IAMInTune/third-party-risk-framework), for vendors that use AI
- [Simple threat modeling](https://github.com/IAMInTune/simple-threat-modeling), for finding problems early
- [Risk assessment case study](https://github.com/IAMInTune/risk-assessment-case-study), with AI risks in a sample register

The levels, rules and timings are my own starting points. This is general guidance, not legal advice.

Product and company names belong to their owners. This project isn't affiliated with or endorsed by them.
