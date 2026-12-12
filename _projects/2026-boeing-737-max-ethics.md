---
layout: project
title: "Engineering Ethics Case Study: The Boeing 737 MAX and MCAS"
description: A structured ethical analysis of the Boeing 737 MAX crashes using the Luegenbiehl framework, examining sensor design, disclosure to pilots, and delegated certification through the ASME Code of Ethics.
technologies: [Engineering Ethics, ASME Code of Ethics, Luegenbiehl Framework, Aircraft Certification, Safety Assessment, Systems Thinking, Technical Writing]
image: /assets/images/boeing-737-max-ethics.png
permalink: /projects/2026-boeing-737-max-ethics/
---

## Overview
In this project, I completed a structured ethical analysis of the Boeing 737 MAX crashes for my engineering ethics course. Over several weeks, I worked through the case using the Luegenbiehl framework: posing ethical "Should..." questions, narrowing them to the most important issues, gathering facts from official investigations, making reasonable assumptions where facts were missing, clarifying value-laden terms, and analyzing each issue against the ASME Code of Ethics. The final steps of the framework identify the practical constraints that made the ideal action difficult and propose ways the problems could have been prevented. As a mechanical engineering student who will soon be signing off on designs myself, I wanted to understand not just what went wrong technically, but how ordinary engineering decisions made under schedule, cost, and organizational pressure added up to two fatal crashes.

## Background
The 737 MAX was Boeing's answer to the Airbus A320neo. Instead of designing a new aircraft, Boeing updated the 737, an airframe that first flew in the 1960s, with larger, more fuel-efficient engines. Because the new engines had to be mounted farther forward and higher on the wing, they changed the aircraft's pitch behavior at high angles of attack. To make the MAX handle like the previous 737 generation, Boeing added the Maneuvering Characteristics Augmentation System (MCAS), which automatically moved the horizontal stabilizer nose-down without pilot input. As a result, pilots and passengers depended on software that most crews did not know existed (U.S. DOT OIG, AV2021020, Feb. 23, 2021, pp. 7–8).

A central business goal of the program was keeping the MAX under the same type rating as the 737NG so that pilots would not need simulator training. Boeing's agreement with Southwest Airlines reportedly promised $1 million per aircraft if simulator training was required (U.S. House Committee on Transportation and Infrastructure, Sept. 2020). That goal shaped how MCAS was designed, described, and certified.

Two crashes followed. On October 29, 2018, Lion Air Flight 610 crashed after faulty data from a single angle-of-attack (AoA) sensor repeatedly triggered MCAS, killing 189 people. On March 10, 2019, Ethiopian Airlines Flight 302 crashed under similar circumstances, killing 157 more (U.S. DOT OIG, 2021, pp. 1, 8). The MAX was grounded worldwide after the second crash and did not return to service until late 2020, after MCAS was redesigned.

## Ethical Issues and Scope
I began by identifying ten ethical issues across stakeholders and power, sociotechnical assumptions, evidence and interpretation, standards and regulation, and incentives and trade-offs:
- Should engineers rely on a single AoA sensor to trigger MCAS when one bad sensor can keep pushing the nose down? (Canons 1, 2)
- Should engineers accept a schedule or budget constraint when it means skipping safety analysis or testing? (Canons 1, 4)
- Is meeting the minimum regulatory standard enough when engineers know the system as a whole could be unsafe? (Canons 1, 2)
- Was it ethical to leave MCAS out of the flight manual and pilot training so the MAX could be released? (Canons 1, 7)
- Is it a conflict of interest for Boeing employees to certify Boeing's design on the FAA's behalf? (Canons 4, 7)
- Did the $1 million per plane training deal with Southwest create an incentive that compromised engineering judgment? (Canons 1, 4)
- Should Boeing and the FAA have grounded the MAX after the first crash? (Canon 1)
- Should a 1960s-era airframe be certified through an amended type certificate? (Canons 1, 2)
- Did engineers have a duty to tell regulators about MCAS's growing authority? (Canons 1, 4, 7)
- Did schedule pressure to compete with Airbus keep engineers from raising safety concerns? (Canons 1, 3, 4)

After collecting facts and clarifying definitions, I narrowed the list to three precise questions. Each one names the people with decision-making authority and the moment they could have acted:
- **Issue 1, Disclosure:** Before the MAX entered service, should Boeing's flight-crew documentation engineers have disclosed MCAS in the pilot manuals?
- **Issue 2, Reassessment:** When MCAS authority increased from 0.6° to 2.5°, should Boeing's safety engineers have required a new hazard assessment of repeated activation?
- **Issue 3, Delegated Oversight:** When making delegated compliance findings, should Boeing's authorized representatives have escalated MCAS concerns directly to the FAA despite employer pressure?

These three issues trace the failure in order. An unreviewed design change made the system more dangerous, the people checking it were not independent, and the final safeguard, an informed pilot, was removed.

## Relevant Facts and Evidence
The facts below come mainly from the U.S. Department of Transportation Office of Inspector General report on the FAA's certification of the 737 MAX 8. I grouped them into material, individual, and organizational facts.

**Material Facts**
- MCAS relied on a single AoA sensor, could activate repeatedly, and had no column cutout, so one faulty sensor could command repeated nose-down inputs (U.S. DOT OIG, 2021, pp. 14–15)
- Boeing's 2016 "Revision D" extended MCAS to low speeds and raised its authority from 0.6° to 2.5° without FAA engineers being aware, exposing crews during takeoff and climb (U.S. DOT OIG, 2021, pp. 16–17)
- Boeing never tested repeated MCAS activations. It assumed pilots would treat them like a runaway stabilizer, so the actual crash scenario was never examined (U.S. DOT OIG, 2021, pp. 16–17)
- On Lion Air 610, faulty single-sensor data repeatedly triggered MCAS and 189 people died. The Ethiopian crash killed 157 more (U.S. DOT OIG, 2021, pp. 1, 8)

**Individual Facts**
- In 2016, an FAA Aircraft Evaluation Group representative verbally approved Boeing's emailed request to remove MCAS from flight crew manuals, so pilots were never told the system existed (U.S. DOT OIG, 2021)
- Boeing employees presented MCAS to the FAA as an extension of an existing system to keep the type rating and avoid simulator training, so the FAA did not focus on MCAS in its training decisions (U.S. DOT OIG, 2021, p. 22)
- Boeing briefed FAA flight test personnel on MCAS's expanded range in May 2016 but never directly told the FAA engineers who approved the aircraft (U.S. DOT OIG, 2021, p. 20)
- In a 2016 internal email, a Boeing ODA advisor warned there was no clear policy for telling the FAA about late design changes and doubted reviewers understood what they were approving (U.S. DOT OIG, 2021, p. 19)
- Some Boeing engineers designed a system and then approved that same design on the FAA's behalf as ODA unit members, removing independent review (U.S. DOT OIG, 2021, p. 33)

**Organizational Facts**
- The FAA's process let Boeing decide which changes were significant. Because Boeing did not flag MCAS, the FAA never made it a focus of certification (U.S. DOT OIG, 2021, p. 8)
- By November 2016, the FAA had delegated 87% of MAX certification plans to Boeing's ODA, including the flight control and stabilizer plans covering MCAS (U.S. DOT OIG, 2021, p. 25)
- In a culture driven by certification schedules, nearly 90% of the FAA's documented MAX oversight happened after certification in March 2017, too late to catch design problems (U.S. DOT OIG, 2021, pp. 28–29)
- A 2016 Boeing survey found that almost 40% of ODA members perceived undue pressure from schedule and cost, pushing them toward approval without enough review (U.S. DOT OIG, 2021, pp. 35–38)
- The FAA's safety assessment guidance dated from 1988 and relied on qualitative judgment, which let Boeing's untested assumptions about pilot reactions pass without validation (U.S. DOT OIG, 2021, p. 18)

## Assumptions and Definitions
Facts will always be missing, so I made several reasonable assumptions based on documented evidence:
- **Decision-making:** It is not known who approved Revision D's increase to 2.5°, or whether anyone redid the hazard analysis. I assume flight test engineers made the change to fix low-speed handling and that schedule pressure meant the original safety assessment was never fully redone. The change was made during flight testing and left out of deliverables sent to the FAA.
- **Individual awareness:** It is not known whether the FAA official who approved removing MCAS from the manuals would have decided differently with full information. I assume that if the official had known about Revision D, MCAS would have stayed in the manuals or required more training. FAA engineers said they were unaware of the expanded range, and the decision was based on the belief that MCAS was unchanged.
- **Financial factors:** It is not known how much Boeing and the airlines expected to save by avoiding simulator training. I assume the savings were large enough to be a central sales goal that shaped how MCAS was designed and presented. Boeing skipped a modern crew alerting system to protect the type rating.
- **Technical alternatives:** It is not known whether Boeing considered feeding MCAS from both AoA sensors. I assume Boeing knew this design was possible but chose one sensor to avoid alerts or procedures that would require extra training. The KC-46 tanker version of MCAS used both sensors, and the MAX's MCAS had to be revised before the fleet could return to service.
- **Organizational culture:** It is not known whether ODA members felt pressured specifically on MCAS approvals. Given how widespread the reported pressure was, I assume some MAX approvals, including MCAS-related ones, were likely rushed.

Value-laden terms also needed clarification, because the ethical verdict changes depending on whose definition is used:
- **Safety:** Boeing would likely define safety as meeting certification requirements. Families would define it as zero preventable deaths. The FAA would define it as compliance with airworthiness standards at an acceptable statistical failure rate. If safety means compliance, Boeing met the bar. If it means preventing foreseeable harm, relying on a single AoA sensor was a clear failure.
- **Acceptable risk:** Boeing would balance risk against cost, schedule, and competition with Airbus. Families would accept only the risk an informed public would knowingly accept. The FAA would use quantified hazard thresholds. Under a business trade-off definition, cost-cutting looks rational. Under informed consent, hiding MCAS made the risk unacceptable.
- **Accountability:** For Boeing, accountability means fines, settlements, and software fixes. For families, it means criminal liability, consequences for leadership, and public acknowledgment of wrongdoing. For the FAA, it means stronger oversight and less delegated authority. If accountability is only financial, Boeing's settlements close the matter. If it requires personal and criminal consequences, justice remains incomplete.
- **Responsibility:** Boeing frames responsibility as shared across pilots, airlines, and regulators. Families place it with the designer who created the hazard. The FAA sees an oversight duty that it partly delegated to Boeing. Shared responsibility diffuses blame, while a designer-centered view holds Boeing engineers and management primarily responsible.
- **Disclosure:** Boeing would define disclosure as sharing only what is legally required. Families would expect every flight-critical system to be revealed openly. The FAA would expect timely submission of all design changes. Under minimal disclosure, omitting MCAS is permissible. Under full disclosure, it is deceptive.

For this analysis, I adopt the definitions centered on the people who carried the risk without having a voice in the decision. Safety means preventing foreseeable harm, acceptable risk means risk an informed public would accept, and disclosure means proactively sharing flight-critical information. Pilots and passengers had the least information and the least power in this case, and the ASME Code directs engineers to hold the public's safety paramount.

## Ethical Analysis
All three issues come down to a conflict between Canon 1 (hold paramount the safety, health, and welfare of the public) and Canon 4 (act as faithful agents for employers while avoiding conflicts of interest). Canon 2 (competence) and Canon 7 (objective and truthful statements) also apply.

**Issue 1: Disclosure.** The primary stakeholders were pilots and passengers. The secondary stakeholders were airlines and the FAA. The decision-makers were Boeing's documentation engineers and management. Canon 4, read as loyalty to Boeing's business goals, favored omitting MCAS to avoid the cost of simulator training. Canons 1 and 7 required disclosure. My answer is yes: MCAS should have been described in the flight crew manual, along with its failure modes and how to disable it. Canon 1 takes precedence, and this holds for any life-critical information. The pilot is the last layer of safety in the system, and leaving MCAS out of the manual did not just omit a detail. It removed that layer. The FAA representative's approval was based on the belief that MCAS was a minor, unchanged system, which stopped being true after Revision D. Engineers who knew about the change were in a better position to recognize that the omission was no longer justified.

**Issue 2: Reassessment.** The primary stakeholders were passengers and pilots. The secondary stakeholders were the FAA and airlines. The decision-makers were Boeing's safety engineers. Schedule pressure, which falls under the employer duty in Canon 4, worked against the thorough reassessment that Canons 1 and 2 required. My answer is yes. Increasing MCAS authority roughly fourfold and extending it to low speeds changed the system's hazard profile, so the original safety assessment no longer described the system being built. A new assessment should have modeled repeated activation caused by a single bad sensor, which would have exposed the untested assumption that pilots would treat it like a runaway stabilizer. Canon 1 comes first, then Canon 2, and this holds for all design changes. Competence includes knowing the limits of your analysis, and approving a change based on an assessment of an older design means working beyond the evidence.

**Issue 3: Delegated Oversight.** The primary stakeholder was the public. The secondary stakeholders were the FAA and Boeing shareholders. The decision-makers were the authorized representatives and Boeing management. ODA members owed loyalty to Boeing as their employer under Canon 4, but while making compliance findings they acted on the FAA's behalf and owed objective oversight under Canons 1 and 7. The structure itself created a conflict of interest, which got worse when engineers approved their own designs. My answer is yes. When an engineer serves as a regulator's delegate, their duty while making that finding is to the regulator and the public. Canon 1 comes first, then Canon 7, and this holds whenever an engineer serves as a regulator's delegate. The warning from Boeing's own ODA advisor about having no policy for reporting late design changes should have gone directly to FAA certification engineers. Canon 4 does not excuse silence here, because it also requires engineers to avoid conflicts of interest, and approving your own work on the regulator's behalf is exactly that kind of conflict.

None of the ideal actions in these three cases were heroic: document the system, redo the hazard analysis when the design changes, and tell the regulator what changed. Each one only required putting Canon 1 ahead of the schedule and the type-rating goal. The same reasoning applies to the period between the two crashes. After Lion Air, there was already evidence pointing to MCAS, yet the aircraft kept flying until the Ethiopian crash about four and a half months later. Once a credible failure mode is linked to fatalities, Canon 1 favors grounding the aircraft until the problem is understood.

## Constraints and Solutions
In the real world, several constraints limited what individual engineers could do. These constraints do not excuse the outcome, but they help explain why capable engineers did not take the ideal actions:
- **Schedule pressure and job security:** Almost 40% of ODA members reported undue pressure, so pushing for a new hazard assessment or a manual change that threatened the type rating could have felt like a career risk
- **Financial incentives:** The simulator training goal and the reported $1 million per plane commitment effectively made "no new training" a requirement, which limited which design options engineers felt they could propose
- **Information silos:** Revision D was made during flight testing and never reached the FAA engineers approving the aircraft, and documentation, safety, and flight test engineers may each have seen only part of how MCAS had changed
- **Unclear responsibility under delegation:** With 87% of certification plans delegated, Boeing engineers could assume the FAA would catch problems while the FAA assumed the ODA process already had
- **Outdated standards:** The FAA's 1988 safety guidance allowed qualitative judgment about pilot reactions, so an engineer could fully comply while relying on an untested assumption
- **Amended type certification:** Certifying the MAX as a derivative focused review on what had changed rather than on how the whole aircraft behaved, which made it easier to present MCAS as a minor extension

Prevention has to happen at multiple levels, with each strategy targeting a specific constraint:
- **Individual level:** Ethics training that directly addresses the conflict between employer loyalty and public safety, documentation habits that create a record when concerns are raised, outside professional networks, and clear guidance that a delegate's duty during a compliance finding is to the regulator
- **Organizational level:** Safety review boards that are independent from program schedules and have the authority to halt certification, a rule that no engineer approves their own design on the regulator's behalf, automatic hazard reassessment and regulator notification for late design changes, and strong whistleblower protections
- **Systemic level:** Less FAA delegation for flight-critical systems, FAA involvement before certification rather than mostly after, updated safety guidance that requires validated pilot response assumptions, whole-aircraft review for major changes to legacy designs, independent review by international regulators, and industry-wide standards so that safety never becomes a competitive disadvantage

Many of these changes were eventually made. MCAS was redesigned to use both AoA sensors and to activate only once per event, pilot training on the system was added, and Congress passed aircraft certification reform in 2020. These fixes came only after 346 deaths, which is why the framework asks how the problems could have been prevented, not just how they were fixed.

## Conclusion
The 737 MAX crashes were not caused by one bad decision. They resulted from a chain of reasonable-sounding decisions, each made under pressure, each technically defensible under a narrow definition of safety, and each weakening a different safeguard. A single sensor fed a system whose authority grew without reassessment. That system was reviewed by engineers who were not independent and was hidden from the pilots who were supposed to be the final backup.

When I answered each "Should..." question with the Luegenbiehl framework, I reached the same conclusion every time: when Canon 1 conflicts with employer loyalty on a life-critical system, Canon 1 wins. The harder lesson is that this conflict rarely looks like an obvious choice between safety and profit. It shows up as a schedule, a type-rating goal, a design change that sounds minor, or a manual that leaves something out. Recognizing those moments and being willing to slow things down when they happen is what I want to carry into my own engineering career.

## What I Learned
This project changed how I think about the gap between meeting a requirement and designing something safe. I learned that the way a value-laden term is defined can decide the ethical verdict before the analysis even begins, and that conflicts of interest can be built into an organization's structure, not just into individual choices.

Additionally, the project improved my understanding of:
- Regulatory compliance as a minimum standard rather than a definition of safety
- Why late design changes need the same scrutiny as the original design
- Applying the ASME canons and resolving conflicts between them
- Separating documented facts from reasonable assumptions
- Prevention strategies at the individual, organizational, and systemic levels

## Key Results
- Narrowed ten ethical questions down to three precise issues, each tied to the people responsible for the decision
- Organized evidence from federal investigations into material, individual, and organizational facts
- Made five evidence-based assumptions to fill gaps in the record
- Compared how Boeing, victims' families, and the FAA would define five value-laden terms
- Resolved each issue with the ASME canons, with Canon 1 taking precedence
- Proposed prevention strategies at the individual, organizational, and systemic levels

## References
- U.S. Department of Transportation, Office of Inspector General. *Weaknesses in FAA's Certification and Delegation Processes Hindered Its Oversight of the 737 MAX 8*, Report No. AV2021020, February 23, 2021.
- U.S. House Committee on Transportation and Infrastructure. *Final Committee Report: The Design, Development & Certification of the Boeing 737 MAX*, September 2020.
- American Society of Mechanical Engineers. *ASME Code of Ethics of Engineers*.
