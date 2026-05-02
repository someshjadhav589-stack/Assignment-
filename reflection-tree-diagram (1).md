```mermaid
flowchart TD
    START([START\nGood evening...]) --> A0_OPEN

    A0_OPEN{A0_OPEN\nWhere are you right now?} -->|Drained / Restless| A1_Q_WORD_HARD
    A0_OPEN -->|Calm / Wired| A1_Q_WORD_EASY

    A1_Q_WORD_HARD[A1_Q_WORD_HARD\nCapture today in one word\nFrustrating / Exhausting / Stuck / Scattered]
    A1_Q_WORD_EASY[A1_Q_WORD_EASY\nCapture today in one word\nProductive / Solid / Mixed / Surprising]

    A1_Q_WORD_HARD --> A1_ROUTE_WORD{A1_ROUTE_WORD}
    A1_Q_WORD_EASY --> A1_ROUTE_WORD

    A1_ROUTE_WORD -->|Productive / Solid| A1_Q_AGENCY_HIGH
    A1_ROUTE_WORD -->|Mixed / Surprising / Exhausting / Scattered| A1_Q_AGENCY_MID
    A1_ROUTE_WORD -->|Frustrating / Stuck| A1_Q_AGENCY_LOW

    A1_Q_AGENCY_HIGH[Axis 1 Q-High\nWhen something went well,\nwhat made it happen?] --> A1_SIGNAL_HIGH{Route}
    A1_Q_AGENCY_MID[Axis 1 Q-Mid\nWhen things didn't go as planned,\nwhat was your first instinct?] --> A1_SIGNAL_MID{Route}
    A1_Q_AGENCY_LOW[Axis 1 Q-Low\nWhen things got difficult,\nwhat was your first move?] --> A1_SIGNAL_LOW{Route}

    A1_SIGNAL_HIGH -->|Prepared / Adapted| A1_Q_CHOICE_INT
    A1_SIGNAL_HIGH -->|Team / Lucky| A1_Q_CHOICE_EXT
    A1_SIGNAL_MID -->|Control| A1_Q_CHOICE_INT
    A1_SIGNAL_MID -->|Frustrated / Wait / Push| A1_Q_CHOICE_EXT
    A1_SIGNAL_LOW -->|Identify change| A1_Q_CHOICE_INT
    A1_SIGNAL_LOW -->|Pulled down / Autopilot / Waited| A1_Q_CHOICE_EXT

    A1_Q_CHOICE_INT["A1_Q_CHOICE_INT ✦signal:axis1:internal\nOne decision you made today —\nwhat drove it?"] --> A1_REFLECT_ROUTE
    A1_Q_CHOICE_EXT["A1_Q_CHOICE_EXT ✦signal:axis1:external\nWas there a moment you had\na choice, even small?"] --> A1_REFLECT_ROUTE

    A1_REFLECT_ROUTE{Dominant pole?}
    A1_REFLECT_ROUTE -->|internal| A1_R_INT["A1_R_INT\nYou see your hand in today..."]
    A1_REFLECT_ROUTE -->|external| A1_R_EXT["A1_R_EXT\nHard days pull attention outward..."]

    A1_R_INT --> BRIDGE_1_2
    A1_R_EXT --> BRIDGE_1_2

    BRIDGE_1_2[/"BRIDGE_1_2\nNow let's shift from how you handled things — to what you gave."/]
    BRIDGE_1_2 --> A2_OPEN

    A2_OPEN{A2_OPEN\nOne interaction today.\nWhat was the shape of it?}
    A2_OPEN -->|Helped / Taught| A2_Q_GIVE
    A2_OPEN -->|Needed support / Unrecognized| A2_Q_RECEIVE

    A2_Q_GIVE[A2_Q_GIVE\nWhen you gave that,\nwhat was underneath it?] --> A2_SIGNAL_CONTRIB{Route}
    A2_Q_RECEIVE[A2_Q_RECEIVE\nWhat did you need\nfrom others today?] --> A2_SIGNAL_ENTITLE{Route}

    A2_SIGNAL_CONTRIB -->|Genuine / Right thing| A2_Q_CITIZEN
    A2_SIGNAL_CONTRIB -->|Expected return / Just asked| A2_Q_ENTITLE_SOFT
    A2_SIGNAL_ENTITLE -->|Credit / Fairness| A2_Q_ENTITLE_HARD
    A2_SIGNAL_ENTITLE -->|Resources / Colleague| A2_Q_ENTITLE_SOFT

    A2_Q_CITIZEN["A2_Q_CITIZEN ✦signal:axis2:contribution\nSomething you did no one asked for?"] --> A2_REFLECT_ROUTE
    A2_Q_ENTITLE_SOFT["A2_Q_ENTITLE_SOFT ✦signal:axis2:entitlement\nCould you have helped — and chose not to?"] --> A2_REFLECT_ROUTE
    A2_Q_ENTITLE_HARD["A2_Q_ENTITLE_HARD ✦signal:axis2:entitlement\nDoes that need for recognition\ntrack with what you gave?"] --> A2_REFLECT_ROUTE

    A2_REFLECT_ROUTE{Dominant pole?}
    A2_REFLECT_ROUTE -->|contribution| A2_R_CONTRIB["A2_R_CONTRIB\nYou showed up with something to give..."]
    A2_REFLECT_ROUTE -->|entitlement| A2_R_ENTITLE["A2_R_ENTITLE\nEntitlement is subtle — a quiet ledger..."]

    A2_R_CONTRIB --> BRIDGE_2_3
    A2_R_ENTITLE --> BRIDGE_2_3

    BRIDGE_2_3[/"BRIDGE_2_3\nLet's look at how wide your circle of concern ran today."/]
    BRIDGE_2_3 --> A3_OPEN

    A3_OPEN{A3_OPEN\nToday's biggest challenge —\nwho came to mind?}
    A3_OPEN -->|Just me| A3_Q_SELF
    A3_OPEN -->|My team / A colleague| A3_Q_TEAM
    A3_OPEN -->|The people we serve| A3_Q_PURPOSE

    A3_Q_SELF["A3_Q_SELF ✦signal:axis3:selfcentric\nDid you notice someone else struggling?"]
    A3_Q_TEAM["A3_Q_TEAM ✦signal:axis3:altrocentric\nDid that awareness change how you acted?"]
    A3_Q_PURPOSE["A3_Q_PURPOSE ✦signal:axis3:altrocentric\nDid end users feel real today?"]

    A3_Q_SELF --> A3_REFLECT_ROUTE
    A3_Q_TEAM --> A3_REFLECT_ROUTE
    A3_Q_PURPOSE --> A3_REFLECT_ROUTE

    A3_REFLECT_ROUTE{Dominant pole?}
    A3_REFLECT_ROUTE -->|altrocentric| A3_R_ALTO["A3_R_ALTO\nYour radius reached beyond yourself..."]
    A3_REFLECT_ROUTE -->|selfcentric| A3_R_SELF["A3_R_SELF\nToday was largely yours..."]

    A3_R_ALTO --> A3_Q_FINAL
    A3_R_SELF --> A3_Q_FINAL

    A3_Q_FINAL[A3_Q_FINAL\nOne thing to carry into tomorrow?]
    A3_Q_FINAL --> SUMMARY["SUMMARY\nToday you leaned {axis1} on agency,\n{axis2} on contribution,\n{axis3} on radius of concern.\n..."]
    SUMMARY --> END([END\nSee you tomorrow.])

    style START fill:#1a1a2e,color:#fff,stroke:#444
    style END fill:#1a1a2e,color:#fff,stroke:#444
    style BRIDGE_1_2 fill:#2d4a3e,color:#cef,stroke:#3a7a5e
    style BRIDGE_2_3 fill:#2d4a3e,color:#cef,stroke:#3a7a5e
    style SUMMARY fill:#3a2d4e,color:#e8d5ff,stroke:#7a5e9a
    style A1_R_INT fill:#1e3a2a,color:#adf,stroke:#2a5a3a
    style A1_R_EXT fill:#1e3a2a,color:#adf,stroke:#2a5a3a
    style A2_R_CONTRIB fill:#1e3a2a,color:#adf,stroke:#2a5a3a
    style A2_R_ENTITLE fill:#1e3a2a,color:#adf,stroke:#2a5a3a
    style A3_R_ALTO fill:#1e3a2a,color:#adf,stroke:#2a5a3a
    style A3_R_SELF fill:#1e3a2a,color:#adf,stroke:#2a5a3a
```
