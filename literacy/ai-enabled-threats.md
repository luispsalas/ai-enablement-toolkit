# When someone uses AI against you: fraud and data theft

*Part of the [AI Enablement Toolkit](../README.md).*

What changes when criminals have AI too, written for organizations that hold other people's personal data: clinics, schools, charities, insurers, small firms with a customer list. It covers the few situations staff are likely to meet, one habit that answers most of them, and what the organization should settle beforehand.

> [!IMPORTANT]
> **Not yet tried with a real team.** The advice is drawn from published warnings and one AI company's reports ([Sources](#sources)). Adapt it with whoever looks after your security.

**Contents:** [What it does not do](#what-it-does-not-do) · [What AI changes](#what-ai-changes) · [Five situations to recognize](#five-situations-to-recognize) · [The habit: check through another door](#the-habit-check-through-another-door) · [What the organization settles beforehand](#what-the-organization-settles-beforehand) · [A ten-minute practice](#a-ten-minute-practice) · [Sources](#sources)

## What it does not do

- **It is not a security program.** It covers what AI changes for ordinary staff. Backups, updates and network protection still matter, and they are not here.
- **It does not teach people to spot fakes.** Some can still be spotted. The FBI warns that AI-made content is *"often difficult to identify"*, so the page relies on checking instead.
- **It is not about your own AI tools going wrong.** For that, see the [agent safety practices](../governance/agent-safety-practices.md) and the [incident playbook](../governance/incident-playbook.md).

## What AI changes

AI makes fraud and data theft quicker to carry out, more convincing, and possible for people with less skill.

- **Good spelling proves nothing.** Mistakes are still worth noticing, but a message without any can be just as false. The FBI warns that criminals use AI to translate and to remove the errors that might have given them away.
- **A familiar voice or face is not proof.** Criminals imitate relatives, directors and officials, and the FBI reports it on live video calls too.
- **Stolen data can be sorted quickly.** In 2025 Anthropic described an attacker who used its coding agent to break into networks, choose which data to take and work out how much ransom to ask. At least 17 organizations may have been affected, including healthcare, emergency services and religious institutions. The attacker threatened to publish the data instead of locking it.

**How common is it?** In 2025 the FBI's complaint center received 22,364 complaints that mentioned AI, with reported losses of about $893 million. Most of that, $632 million, was investment fraud. These are complaints people chose to file, mostly in the United States, and the report says many victims do not realize AI was involved. Read them as a sign that this happens, and not as a rate.

## Five situations to recognize

| What arrives | What it may be | What to do |
|---|---|---|
| **An urgent request for money or a change of bank details,** from a director, a supplier or a relative, by email, voice note or video | Someone imitating them | Stop. Call back on a number you already had. A second person approves any change of bank details |
| **A caller who wants an account reset or a record read out,** and knows a lot about the person | Someone using data stolen elsewhere | Follow the same identity steps every time. Knowing personal details proves nothing, because those details may have been stolen |
| **A very good remote candidate** who avoids meeting, or whose voice and lips do not match | Someone after access to your systems. The FBI and Anthropic both describe North Korean operators who got remote jobs this way | Check past employers and schools directly. Meet in person where you can. Give new staff only the access the first weeks need |
| **A document or photo offered as proof,** such as an ID, a receipt or a medical note | A generated image | Confirm with whoever issued it, when the decision matters |
| **A message saying your data has been stolen,** with samples and a deadline | Extortion, true or not | Do not answer or pay on your own. Keep the message, and tell the person in charge at once |

## The habit: check through another door

**When a request involves money, access or someone's personal data, confirm it through a channel you already had before the message arrived.** Call the number in your own records. Walk to the person's desk. Do not reply to the message, use the number it gives, or follow its link.

It works however good the imitation is, because you are not judging the imitation.

Three things make it stick:

- **Nobody is in trouble for checking.** Leaders say so in public, and accept being called back themselves.
- **Urgency is a reason to check.** Most of these messages depend on hurry, or on asking you to keep it quiet.
- **Reporting a mistake early is welcome.** Someone who clicked and says so in five minutes has done the organization a favor.

## What the organization settles beforehand

| Decision | Why |
|---|---|
| **Which requests always need a second channel** and a second person. Write the list, starting with payments, bank details, password resets and exports of personal data | People should not have to decide under pressure |
| **What personal data you can stop keeping.** Delete what you no longer need and have no duty to keep | Nobody can steal or publish what you do not have |
| **Who can export many records at once,** and who would notice | Data theft is usually a large copy that nobody saw |
| **A second step at sign-in** for email and every system that holds personal data | A stolen password alone is then not enough |
| **Who leads if it happens,** and which reporting deadlines apply | The [incident playbook](../governance/incident-playbook.md#deadlines-to-check) lists some to check |
| **What staff may paste into AI tools** | Data in an unapproved tool is one more copy outside your control ([acceptable use](../governance/acceptable-use.md)) |

## A ten-minute practice

Use it in a team meeting, with a request your team really gets.

1. Read this aloud: *"It's me. I'm about to go into a meeting. The supplier changed banks, and the payment has to go out today. I'll send you the details. Please don't bring anyone else in, I'll explain later."*
2. Ask each person what they would do first, and which number they would call.
3. Find out whether that number is written down somewhere everyone can reach.
4. Write down what was missing, with an owner and a date.

**What to look for:** everyone knows they should check. The practice is there to find out whether they *can*, with the numbers and the permission they have today.

## Sources

Read on December 24, 2026. The figures come from the FBI's own report, and the cases from the company whose product was misused.

- FBI, [2025 IC3 Annual Report](https://www.ic3.gov/AnnualReport/Reports/2025_IC3Report.pdf), section *Artificial Intelligence (AI) Used in Cybercrime*: the complaint and loss figures.
- FBI, [Criminals Use Generative Artificial Intelligence to Facilitate Financial Fraud](https://www.ic3.gov/PSA/2024/PSA241203) (December 2024): AI used to remove errors, cloned voices, false documents, live video, and hanging up to call back.
- FBI, [Senior US Officials Impersonated in Malicious Messaging Campaign](https://www.ic3.gov/PSA/2025/PSA250515) (May 2025): the quoted warning.
- FBI, [North Korean IT Worker Threats to U.S. Businesses](https://www.ic3.gov/PSA/2025/PSA250723-4) (July 2025): checks for remote candidates.
- Anthropic, [Detecting and countering misuse of AI](https://www.anthropic.com/news/detecting-countering-misuse-aug-2025) (August 2025): the extortion and remote-worker cases. The company tells its own story here, and says it banned the accounts.

*Related wiki concepts:* [Data Leakage](https://luispsalas.github.io/applied-ai-concepts/concepts/data-leakage-ai-systems.html) · [AI Literacy](https://luispsalas.github.io/applied-ai-concepts/concepts/ai-literacy.html)
