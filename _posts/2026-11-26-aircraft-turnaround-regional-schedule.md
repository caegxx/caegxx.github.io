---
title: "Aircraft Turnaround: Finding the Minutes That Shape a Regional Schedule"
date: "2026-11-26 14:27:00 +0700"
categories: ["Aviation", "Operations"]
tags: ["aircraft turnaround", "ground operations", "schedule planning", "regional aviation", "A-CDM", "operational resilience"]
description: "How to plan and improve aircraft turnaround through defined milestones, critical-path analysis, comparable performance data, realistic readiness forecasts, and the effect on the full aircraft rotation."
---


An airline removes five minutes from a turnaround to make another rotation fit. The aircraft can complete the individual ground tasks within the revised interval on a good day, and the weekly plan appears workable. Several weeks into operation, small delays accumulate and the last flight regularly departs late.

The scheduled turnaround is a commitment about how a local operation will perform within a network. Assessing it requires more than a record of the fastest completed turn. The planner needs to understand which activities control readiness, how performance varies, and what happens when the incoming aircraft is already late.

## 1 Define the interval and the event being measured

Use explicit start and finish events. Scheduled ground time is the interval between the planned in-block arrival and planned off-block departure. Actual ground time between actual in-block and actual off-block includes whatever holds the aircraft on its stand during that interval.

That observed interval does not always measure the time needed to complete the airline's ground process. An aircraft may be ready but waiting for a departure sequence or clearance. Conversely, a late off-block time can reflect unfinished handling even when a nominal departure slot exists.

EUROCONTROL's A-CDM specification distinguishes scheduled off-block time, estimated aircraft readiness through the target off-block time, and the target start-up approval time informed by the departure sequence and traffic situation. [1] Keeping those concepts separate helps identify which part of a delay the airline and its partners can address.

Agree how the timestamps are captured and who updates estimates. Door closure, completion of loading, ground readiness, and actual movement are different events. Comparing records with inconsistent definitions can make one station appear faster without demonstrating an operational improvement.

## 2 Build the local process before choosing the target

List the services required for the actual turnaround. Identify the inbound and outbound passenger flows, baggage and cargo workload, cabin requirements, technical work, crew arrangements, and documents needed before departure. Include activities that occur before arrival, such as preparing equipment and completing relevant passenger processes.

Then map dependencies and permitted overlaps using the applicable operator and station procedures. Some work can progress in parallel; other work depends on an earlier activity or on a resource becoming available. Shared vehicles, stands, or teams can create constraints outside the aircraft itself.

IATA describes its Ground Operations Manual as a means of standardising handling processes and procedures, with coverage including turnaround, load control, baggage, and coordination. [2] A schedule improvement should be developed within the procedures applicable to the operation. A shorter planning target does not change those requirements.

Segment the operation where conditions differ materially. A remote stand with buses, a contact stand, a crew change, or a flight with a large baggage load may need a different planning assumption. A turnaround demonstrated under one set of conditions should not be applied across every station and flight.

## 3 Find the sequence that determines readiness

A simple hypothetical example shows why local time savings do not always become departure savings. Set actual in-block time as minute zero. Assume the following completion times for three workstreams, after respecting all dependencies within each stream.

| Illustrative workstream or stage | Completion after in-block | Role in this simplified model |
| --- | ---: | --- |
| Passenger and cabin workstream | Minute 29 | Required before the final stage |
| Baggage and cargo workstream | Minute 31 | Required before the final stage |
| Operational documentation workstream | Minute 28 | Required before the final stage |
| Final preparation stage | Four minutes after all three are complete | Ground readiness at minute 35 |

The labels are analytical groupings, not a sequence of operating instructions. Actual activity overlap, staffing, and completion criteria come from the relevant procedures. The assumed durations are not minimum or recommended turnaround times for any aircraft type.

In this example, baggage and cargo determine when the final stage can begin. Completing the passenger workstream four minutes earlier leaves readiness at minute 35 because the minute-31 dependency remains.

Reducing the baggage workstream by six minutes, to minute 25, makes the passenger workstream at minute 29 the new constraint. Readiness becomes minute 33, a two-minute improvement rather than six. If passenger completion also moves to minute 25, documentation at minute 28 controls the start of the final stage and readiness becomes minute 32.

The critical path can move after an improvement. Measure the effect on the complete turnaround and investigate the next limiting dependency before committing another reduction in the timetable.

## 4 Plan for a distribution of outcomes

A best observed turn establishes that the operation has achieved a particular result under particular conditions. It does not show how often the same result can be delivered. An average also conceals the tail of longer turns that can affect the later rotation.

Consider a constructed sample of 100 comparable turns. Suppose ground readiness was achieved within 30 minutes in 55 cases, within 35 minutes in 80 cases, and within 40 minutes in 90 cases. These are cumulative counts: 20 of the sample exceeded 35 minutes and ten exceeded 40 minutes.

A 35-minute allocation would have covered readiness for 80% of that sample. A 40-minute allocation would have covered 90%. Those figures are sample descriptions, not guaranteed future performance or departure-punctuality probabilities. Additional waiting for departure clearance is outside the readiness measure.

Decide which conditions belong in the planning sample. Separate predictable operational differences from exceptional events, while retaining visibility of disruption exposure elsewhere in the schedule assessment. Removing every difficult turn from the data can produce a target that works only when nothing goes wrong.

Review the data after staffing, equipment, passenger volume, or procedures change. A percentile estimated from a different operating arrangement may no longer represent the service being planned.

## 5 Test how the turn handles a late arrival

Ground time affects the transfer of incoming delay to the next departure. A simplified example can isolate that relationship without assuming that flight crews will recover time in the air.

Suppose the aircraft reaches its stand 12 minutes late, and the applicable ground process takes 32 minutes. With 40 minutes between scheduled in-block and scheduled off-block, it becomes ready four minutes after the planned departure. With a 35-minute allocation, it becomes ready nine minutes late.

| Same late arrival and ground process | Forty-minute allocation | Thirty-five-minute allocation |
| --- | ---: | ---: |
| Arrival delay | 12 minutes | 12 minutes |
| Ground process duration | 32 minutes | 32 minutes |
| Ground readiness delay relative to planned departure | 4 minutes | 9 minutes |

The calculation adds arrival delay to process duration and subtracts the scheduled ground interval, with readiness delay bounded below at zero. It excludes further constraints such as departure sequencing, connecting-passenger decisions, or a crew limitation. Those need to be assessed before estimating actual off-block performance.

Moving from 40 to 35 minutes has removed five minutes of recovery opportunity in this example. Whether that trade is worthwhile depends on what the shorter schedule enables and the cost of the resulting disruption exposure.

## 6 Use one credible readiness estimate

Several parties can hold different views of the same departure. The handler may know that loading is incomplete, the station may still be working towards the published departure, and operations control may have an incoming-aircraft estimate that makes both assumptions obsolete.

Assign responsibility for consolidating a readiness estimate and updating it when a consequential dependency changes. Record the reason for the revision so that downstream teams can distinguish a handling constraint from a departure-sequence constraint.

EUROCONTROL describes A-CDM as a process of accurate and timely information exchange among airports, aircraft operators, handlers, ATC, and the Network Manager, focusing particularly on turnaround and pre-departure activity. [3] The operational principle is useful even where a station does not use the full European implementation. Local procedures still determine the actual messages, responsibilities, and required timing.

A target off-block time should represent the expected readiness described by the applicable process. It should not be held at the timetable merely to avoid acknowledging a delay. Equally, readiness should not be assumed to grant immediate departure approval: the A-CDM specification separately identifies target start-up approval time. [1]

Useful communication identifies the outstanding activity, expected completion, and effect on readiness. A general message that everyone is trying to depart on time provides little information for replanning the remaining rotation.

## 7 Evaluate improvements across the aircraft day

Compare a proposed change with the complete aircraft rotation, including the first departure, later airport constraints, and the required return to base. A local reduction has little commercial value if it only creates an unusable gap elsewhere.

For a hypothetical day with six flight sectors and five intervening turns, cutting each scheduled ground interval by five minutes reduces the nominal elapsed aircraft day by 25 minutes, assuming all other timings can move accordingly. That does not automatically create capacity for another flight. The next service also requires sufficient block time, usable airport timings, crew availability, and the required ground arrangements.

Assess improvements that remove waiting rather than relying only on faster physical work. Equipment positioned before arrival, consistent documents, and resources assigned to the actual flight workload can be candidates for investigation. Their benefit needs to be demonstrated in the station's complete process and within its operating procedures.

Retain recovery time deliberately where it protects a consequential connection, a constrained airport arrival, or the last rotation. Compare that value with the contribution of any additional flying the tighter plan would enable. The shortest ground interval and the strongest daily schedule need not be the same choice.

## 8 Verify the change before publishing a tighter programme

Trial a change under representative conditions and record both process milestones and actual movement. Compare flights with similar workloads and operating arrangements. If passenger numbers or stand assignments changed during the trial, account for that before attributing all improvement to the intervention.

Monitor the frequency and size of overruns as well as typical performance. Include handling quality and operational events in the review so that a better time statistic is not accepted at the expense of other required outcomes. An apparent gain from a changed timestamp definition should be identified separately.

Review the effect on downstream flights, customer disruption, and resource commitments. A local team may perform better while the rotation still arrives late because a different constraint now controls the outcome.

Once the evidence supports a new planning assumption, document the conditions under which it applies and the response when those conditions are unavailable. This gives network planning, operations control, and the station a shared basis for the next schedule.

## Closing

Turnaround management improves a regional schedule when it connects local work with credible readiness and the needs of the full rotation. Define the events, find the controlling dependencies, and measure the variability before removing minutes. The resulting timetable can then reflect an operation the airline and its partners have evidence they can deliver.

## Sources and scope

1\. EUROCONTROL. Specification for Airport Collaborative Decision Making, Edition 1.0, 30 January 2025. The glossary distinguishes SOBT, TOBT, and TSAT. [Open source](https://www.eurocontrol.int/sites/default/files/2025-01/eurocontrol-specification-for-acdm.pdf)

2\. IATA. IATA Ground Operations Manual, public description of the manual's purpose and coverage. No specific handling procedure is reproduced in this article. [Open source](https://www.iata.org/en/publications/manuals/iata-ground-operations-manual/)

3\. EUROCONTROL. Airport collaborative decision-making, concept overview. The European implementation provides context; this article does not assume identical procedures at Southeast Asian airports. [Open source](https://www.eurocontrol.int/concept/airport-collaborative-decision-making)

Sources checked on 26 November 2026. All activity times, sample counts, and rotation calculations are constructed illustrations and the author's analysis. They are not aircraft-specific standards, station performance records, or instructions for conducting ground operations. Applicable operator and airport procedures determine the permitted activities and their sequence.
