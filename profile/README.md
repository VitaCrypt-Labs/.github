# VitaCrypt

**Your whole health in one profile.**

VitaCrypt is an app that reads eight kinds of health data together: blood tests, DNA, gut reports, body measurements, wearable readings, daily check-ins, questionnaires, and the air and UV where you live.

[Try the demo](https://app.vitacrypt.xyz/demo) (fictional person, synthetic data, no sign-up) · [Website](https://vitacrypt.xyz) · [What happens to your data](https://vitacrypt.xyz/data)

## What the app does

You add the sources you have; each one is optional. VitaCrypt looks for links between them, such as a vitamin D result next to your gene variants, the UV where you live and how often you get morning daylight. It searches published research for each link and shows which parts have been studied together, which have not, and what is only a hypothesis.

| Your sources | Today: links in your data | One link, with its studies |
|---|---|---|
| <img src="img/profile.jpg" width="240" alt="Profile screen: six of eight sources added, with labs, DNA, gut and wearable up to date"> | <img src="img/today.jpg" width="240" alt="Today screen: four links found in the data, the first about a vitamin D result below range"> | <img src="img/link.jpg" width="240" alt="Link diagram: genes and UV light studied together in two studies, morning daylight with no study, all leading to vitamin D"> |

| Trends between labs | Air and UV where you live | Lab Agent: the plan after a new lab |
|---|---|---|
| <img src="img/trends.jpg" width="240" alt="Trends screen: LDL cholesterol compared with the previous lab and the reference range"> | <img src="img/environment.jpg" width="240" alt="Environment screen: air quality index, fine particles, ozone, UV and pollen for Los Angeles"> | <img src="img/lab-agent-plan.jpg" width="240" alt="Plan screen: habits marked Cited or Hypothesis, with counts of repeat tests and topics for a specialist"> |

Screens from the demo. Alex is a fictional person and all the data is synthetic.

From a link you can add a small habit and track it. A monthly report puts the changes on one page, which you can save as a PDF or share with your clinician through a private link.

The Lab Agent is the part of the app that follows up on blood tests. When you add a new lab and start the check, it compares the results with your last lab and your DNA and plans habits, a repeat test and questions for your clinician. At the next lab it looks at which markers moved and which habits to keep. A marker that moved after a habit was not necessarily moved by it.

VitaCrypt is not medical advice. It gives no diagnoses and never sets a dose; clinical topics become questions for your clinician.

## Who can read your data

Health records are encrypted at rest with a separate key for each person. Our server holds those keys, so this is not end-to-end encryption: the software, and the founder as its operator, can technically read the data. Deleting your health data destroys your key.

Some data also leaves the server. Anthropic's Claude receives the text of a lab report you upload, after the lines we recognise as personal are removed. To find and explain links, the app sends Claude health facts such as lab values and DNA variants, without your name or email. The Lab Agent sends less: gene codes and short facts such as "vitamin D, low, falling", without exact lab values. The [data page](https://vitacrypt.xyz/data) lists every recipient and what is not finished yet.

## Status

Early-stage, built by [Paul Burg](https://paulburg.com). The founder has tested it on real labs, and the redesigned app and demo are live. We are checking onboarding before the first testers join. The beta will be free and open in small groups, with no date set.

## Repositories

| Repository | What is in it |
|---|---|
| [twin-leakage-ledger](https://github.com/VitaCrypt-Labs/twin-leakage-ledger) | Research code on synthetic data: how much a health agent's messages reveal to each recipient over time. Separate from the product. |
| [vitacrypt-landing](https://github.com/VitaCrypt-Labs/vitacrypt-landing) | Source of vitacrypt.xyz |

The app's code is private.
