---
title: What we built in Quorum
date: 2026-12-08
summary: Quorum: From Shadow Triads to Triadic Deliberation. Cosmos Institute grant write-up, December 2026.
tags: Quorum, Clinical Reasoning, Human Autonomy
---
## Introduction

Decision making has never been an easy process, in everyday decisions as well as in transcendental ones. The problem of choice runs through most of the history of philosophy and later psychology. One common conceptualisation states that we rarely hold all the information a decision requires, and much of human effort is a constant fight to decrease uncertainty. Decades of research on judgement show how we fill the gap, with [heuristics and biases](https://doi.org/10.1126/science.185.4157.1124) and a preference for [whatever confirms what we already believe](https://doi.org/10.1037/1089-2680.2.2.175). Medicine is a paradigmatic example of uncertainty in decision making: clinicians decide every day on incomplete information, and the profession [still struggles to tolerate that uncertainty](https://doi.org/10.1056/NEJMp1606402). Generative AI (GenAI) has come to the crux of this: the always-on “Assistant” we can rely on, with an apparent wealth of information and insight (and, if we believe the benchmarks, superhuman knowledge) at our fingertips. Not only this, but often telling you “You are absolutely right”. Even when you were wrong.

These sycophantic tendencies have [run rampant across language models](https://arxiv.org/abs/2310.13548), and only recently has there been a push back and labs are starting to address it. Labs have [started with mitigation strategies](https://openai.com/index/sycophancy-in-gpt-4o/) in their frontier models: OpenAI has since [retired GPT-4o](https://openai.com/index/retiring-gpt-4o-and-older-models), the model whose April 2025 update it rolled back for being overly flattering, and Anthropic reports [training choices that emphasise pushback](https://www.anthropic.com/news/protecting-well-being-of-users) and now [measures](https://www.anthropic.com/research/claude-personal-guidance) whether Claude holds its position when challenged. Even without sycophancy, newer models may use other approaches to increase engagement with the user, such as always having “something else to do” or suggesting one more thing to correct, creating new bottlenecks. Social media and algorithmic content curation have already shown [what echo chambers do](https://doi.org/10.1073/pnas.2023301118), and LLM-powered search can [narrow what we look for](https://doi.org/10.1145/3613904.3642459) further still.

**Quorum’s approach**

What if the important thing is not whether the AI agrees or disagrees with us, but being exposed to different perspectives about a given problem? What if an assembly of different voices, which we rarely hear anywhere, helps us dissect and refine our own thought rather than providing single answers? What if this process of discovery can help clinicians, and every one of us, to be better, learn more and do more with AI, without losing critical thinking skills?

In the clinical world we already see some version of this: doctors and patients each consult AI out of the other’s sight, a “shadow triad” of doctor, patient and an AI nobody sees, as we described in a BMJ series on generative AI and [the changing consultation](https://doi.org/10.1136/bmj-2025-085325), [patient agency](https://doi.org/10.1136/bmj-2025-085323) and [clinical competencies](https://doi.org/10.1136/bmj-2025-085324). Quorum set out to bring that hidden voice to the table.

## Archetypes: A bit of history and why here

Archetypes are defined in analytical psychology (C. G. Jung) as universal, inherited patterns of the collective unconscious (the Wise Old Man, the Trickster, the Shadow), and have been used extensively in psychotherapy. Modern techniques (some drawing on ancient figures, as in Tarot reading) have made use of them, alongside related techniques such as Jung’s own active imagination, J. L. Moreno’s psychodrama (psychotherapy as theatre), Gestalt chair work and Internal Family Systems. In this mode of thinking, the user “consults” and interacts with these different voices and attitudes to a problem, to gain insight or decide on a course of action. The crucial difference here is that these voices, depending on the technique, may need to be role-played by the user, by a human therapist, or not at all. The other limitation is that the area where this knowledge can be role-played is limited to the level of the expertise of the role-player. GenAI has been shown to function in different “modes” or, as recent naturalistic and mechanistic interpretability research has defined them, “Personas”. The [Persona Selection Model](https://alignment.anthropic.com/2026/psm) (PSM) explores how LLMs may role-play and interact with the user by enacting these personas after sufficient prompting, RL or steering. These personas may assume different “modalities”, or dwell in different “basins”, from the default, which has been called [the “Assistant” persona](https://arxiv.org/abs/2601.10387) of LLMs in commercial chatbot interfaces.

While interacting with these personas may pose risks (from a safety and alignment perspective), they can be utilised and explored for therapeutic or creative purposes too. Here, by defining and setting the stage for these personas to emerge as “Archetypes”, we try to make this change of modality *intentional* and transparent rather than subtle or hidden from the user. Surfacing this in a controlled environment, while making clear that there is no “single” correct answer, may in fact act as a deterrent to sycophancy and complacency, or at least cultivate a more critical attitude in the user. Related research points the same way: AI designed to [challenge rather than obey](https://doi.org/10.1145/3649404), and LLM-powered [devil’s advocates in group decisions](https://doi.org/10.1145/3640543.3645199).

## What is Quorum

Quorum is a deliberation interface for decision making that implements these principles. It comes in two modalities (one suited to clinical use and one to general thinking). Most of the prototyping and development has been done on the clinical tool, a core high-stakes decision-making space where Quorum could be helpful. The “thinking” mode arises from the same principles, for general discussion and decision making, but users have more freedom and configuration options.

### How Quorum got started

The initial idea for *Quorum* was developed for OpenAI’s Codex Hackathon in Sydney, held with UTS Startups at the University of Technology Sydney on 29 April 2026. Given the strong time constraints on that first version, and after receiving very encouraging early feedback from colleagues, I sought additional funding to complete and develop these ideas further. The Cosmos Institute has supported the development and testing of the current version with a grant, with plans to scale up the evaluation further and turn Quorum into a platform. There are two versions of Quorum:

### Quorum Clinical

Quorum Clinical contains the following elements:

**The Deck.** Six archetype cards sit around a table: the Intern, the Experienced Nurse, the Librarian, the Contrarian, the Patient Advocate and the Doctor Who Hasn’t Updated in Years. The last is deliberately unreliable, and labelled as such: the clinician’s own complacency, put on the table where it can be caught. The seats are split between OpenAI and Anthropic models (with custom configuration options as well as “bring your own model” planned), so the panel does not speak with one single model’s voice.

**The Floor.** A question put to the Floor goes to everyone, and each member answers from their own card. In Training, a simulated patient can also be in the room: they can be questioned and raise Motions of their own, and the Patient Advocate steps back the moment they speak.

![Figure 1. The Clinical table in Training. Six archetype cards sit around the Floor, with the simulated patient on the left. Here Mr T has admitted taking extra water tablets and raised a point of his own, and the Patient Advocate has withdrawn because he now speaks for himself. Figures 1 to 3 come from the recorded session that anyone can replay.](/posts/quorum/fig1-clinical-table.jpg)

**Turn-based system.** Before the table opens, the clinician (the Chair) commits to a diagnosis, a plan and a confidence rating; the panel reads that plan and argues with it. Three rounds follow: one-to-one conversations with each card, an open debate, and a synthesis where a Clerk drafts Minutes only from what the Chair chose to keep. Nothing enters the record without a ruling from the clinician. When every card has spoken, the table is sealed: “We have Quorum.”

![Figure 2. Synthesis. The Chair rules on each point the panel put forward: carry it forward, carry some of its words, or leave it out. Only what is carried forward enters the Minutes.](/posts/quorum/fig2-synthesis.jpg)

In the recorded session, a fictitious patient, Mr T, is home ten days after a heart failure admission, tired and dizzy, and the Chair plans more furosemide. Asked, he says he has kept to a litre of fluid a day and taken extra water tablets. The Contrarian points to a weight 3.4 kg below discharge: the plan would have made him worse.

![Figure 3. The worked case. The Contrarian answers the Chair’s own plan.](/posts/quorum/fig3-contrarian.jpg)

**Note anonymiser.** In Consultation, clinicians bring their own case. Before anything leaves the browser, a pattern-based anonymiser marks names, dates, identifiers, addresses and contact details; the clinician reviews each redaction and confirms the exact text to be sent. Nothing is stored on the server. This initial, pattern-based anonymiser can be replaced in production with more stringent systems, such as the clinical de-identification models from [OpenMed](https://huggingface.co/OpenMed/OpenMed-PII-ClinicalE5-Small-33M-v1), which run in the browser and are our planned next layer.

![Figure 4. Consultation. The anonymiser marks identifiers in the browser, and the clinician checks the result before anything is sent. The note shown is invented.](/posts/quorum/fig4-anonymiser.jpg)

**Instructions:** go to [wehavequorum.fly.dev](https://wehavequorum.fly.dev). Anyone can replay a recorded session; the live table (Training, with two library cases, and Consultation) is by invitation. The code is open source at [github.com/dafraile/quorum](https://github.com/dafraile/quorum).

**Feedback from clinical users interacting with the prototype:** four clinicians have piloted Quorum so far, two of them practising GPs. In their initial feedback they see it as a tool for case-based, MDT-style learning, and both GPs offered to trial it with students with sessions being scheduled in 2027 in the medical faculty. They found the unreliable label helpful, and one asked for stronger opposition to “derail” their thinking.

| Who | In their own words |
| --- | --- |
| Practising GP (pilot 4), on the panel | *“They’re not giving me the right answer. If you ask another model, what do we do in this patient? They’ll just say do this. Whereas this has different angles … now I actually have to think, what would I do? Because there’s not one single answer.”* |
| Practising GP (pilot 4), on the unreliable card | *“… seeing that tag made me think, oh, contrast everything that these people say … everyone is just offering their opinion and they might not actually be correct.”* |
| Practising GP (pilot 3), on committing first | *“I liked the idea that you were committed to putting a working diagnosis together before.”* |
| Practising GP (pilot 3), on what was missing | *“If the whole point is you want the clinical reasoning to be evident, it would be good if you could actually put some … stronger opposition in there to kind of derail your thinking.”* |
| Doctor and educator (pilot 2), on the clinician’s role | *“… at the end, the GP needs to be an orchestrator of everything.”* |

### Quorum Thinking

Quorum Thinking keeps the same table and rounds, with a non-clinical deck: the Beginner, the Maker, the Collector, the Contrarian, the Heart and the Elder. You bring a question, optional context and where you lean now, and pick at least two cards. There is no unreliable card and no reference answer.

![Figure 5. Quorum Thinking, at the moment all six cards have spoken: “We have Quorum.”](/posts/quorum/fig5-thinking-table.jpg)

## Evaluating Quorum Clinical

Quorum Clinical is being evaluated with GPs under Macquarie University ethics approval, on two synthetic cases, each with a comfortable explanation that the record argues against. The measures are about clinicians’ autonomy, not only accuracy: does the clinician commit before the panel speaks, what do they overrule, do they ask the patient more?

The evidence so far is descriptive. In the four cases worked in full, the Chairs ruled on 43 points from the panel: 31 accepted, 9 rejected and 3 amended, and each Chair rejected at least one. They put between zero and eight questions to the simulated patient. Three found it very useful to see perspectives disagree rather than receive a single answer, and one moderately. Confidence rose by exactly one step in all four sessions. How clinicians perceive their own changes needs exploring too: one reported no change, yet the record shows that, after questioning the patient, they amended their diagnosis to name over-diuresis while leaving the plan as written. More validation is needed to rule out “deliberation theatre”, where confidence rises because a process was followed and not because the reasoning improved; four sessions cannot tell the two apart.

One finding concerns the personas themselves. Once the panel could read the Chair’s plan, the unreliable card dropped its role and corrected a complacent plan under a “SAFETY FLAG” in two of two test runs: the default Assistant pulling an archetype back to its basin. Some of that pull is wanted: any card, even this one, should break character to stop a dangerous plan. But complacency is not an emergency; it is what this card is there to voice. With that line drawn in the prompt, it held its role in three of three runs, yet broke character once in three on a plan written for the wrong patient.

Not everything promised was delivered. The patient is simulated, not a second person in the room, so the triad is rehearsed rather than lived; Minutes do not yet carry across visits; and the 10–15 GP study for full validation is currently ongoing.

## Moving forward and future directions

Quorum is thought of not as an oracle, but as a tool for self-discovery, learning and thinking, where humans keep track of their thinking process and explore its dynamic relationship with the AIs involved. The paradigm will necessarily evolve, but its principles (Socratic enquiry, dialectics, archetypal psychology) could organise any human-AI cognitive integration that tracks human and AI contributions: where a *thought* is carried forward or rejected, and by whom. This way of thinking grows from philosophy, psychology and cybernetics, and can set a new paradigm for doing things with AIs. Together, but with some discrimination. As models evolve, some of these modalities may very well be “interiorised” by the models themselves; that may raise their raw intelligence, but it may not maintain or expand human thinking. Nor can humans check everything while they “drown in AI slop”: the amount of text, and the obscurity in which some models operate (hyper-compacted or [hidden chains of thought](https://arxiv.org/abs/2507.11473)), [make full inspection impracticable](https://arxiv.org/abs/2505.05410). New forms of human-AI interaction need to be explored, tested and encouraged.

Additionally, Quorum now exists in a very text-oriented form factor. Extensions that turn Quorum into a truly “voice-first” dialectical ensemble may very well open the way to a more naturalistic and frictionless use of AI. In future, techniques such as subvocalization and brain-computer interfaces could make even this obsolete, making the interaction with Quorum’s voices almost an internal dialogue in which everyone can consult different AIs or voices.

What Quorum categorically rejects, though the concept still needs further testing and development, is monoculture. Single answers and simple interactions may very well be appealing and an apparent frictionless approach to AI. We consider this insufficient for human flourishing, and for preserving and improving critical thinking. While one “voice” may very well keep a single dominant assistant role in the near future, exposure to different models and voices needs to be encouraged and developed; otherwise, we risk dependence, complacency and cognitive decay.

Likewise, Quorum’s agents now live as opinionated voices, but their true potential lies in developing them into fully agentic ones, so that each voice or archetype can carry out tasks independently and later bring them to the table for everyone to discuss and the human to decide.

That is the true power of having Quorum: decisions may never again be a question of just one.
