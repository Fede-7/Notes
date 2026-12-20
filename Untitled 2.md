```mermaid
flowchart TD
    subgraph DIC["DICEMBRE · Preappello"]
        TW["Tecnologia Web<br/>(Preappello)"]
        D_TW{"Passato?"}
        TW --> D_TW
    end

    subgraph GEN["GENNAIO"]
        SCELTA{"Quale coppia<br/>scegli?"}
        OPT_A["Opzione A:<br/>Reti + Ing. del Software"]
        OPT_B["Opzione B:<br/>Ing. del Software + Geometria"]
        TW_FAIL["Recupero Tecnologia Web<br/>+ Reti + Ing. del Software"]

        SCELTA --> OPT_A
        SCELTA --> OPT_B
    end

    subgraph FEB["FEBBRAIO"]
        FEB_A["Analisi e Prog. Algoritmi<br/>+ Geometria<br/>(non fatta a Gennaio)"]
        FEB_B["Analisi e Prog. Algoritmi<br/>+ Reti<br/>(non fatta a Gennaio)"]
        FEB_REC["Analisi e Prog. Algoritmi<br/>+ recupero esame<br/>non passato a Gennaio"]
        D_FEB{"Tutto superato<br/>entro Febbraio?"}

        FEB_A --> D_FEB
        FEB_B --> D_FEB
        FEB_REC --> D_FEB
    end

    subgraph MAR["MARZO · Rete di sicurezza"]
        MAR_REC["Esami non superati<br/>(o rimandati da Gen/Feb)"]
    end

    FINE(["Sessione completata"])

    %% Dicembre -> Gennaio
    D_TW -->|"Sì"| SCELTA
    D_TW -.->|"No"| TW_FAIL

    %% Gennaio -> Febbraio
    OPT_A -->|"Passati"| FEB_A
    TW_FAIL -->|"Passati"| FEB_A
    OPT_B -->|"Passati"| FEB_B

    OPT_A -.->|"Qualcosa non passato"| FEB_REC
    OPT_B -.->|"Qualcosa non passato"| FEB_REC
    TW_FAIL -.->|"Qualcosa non passato"| FEB_REC

    %% Febbraio -> Marzo / Fine
    D_FEB -->|"Sì"| FINE
    D_FEB -.->|"No"| MAR_REC
    MAR_REC --> FINE

    %% Stili ad alto contrasto (tema chiaro e scuro)
    classDef exam fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    classDef decision fill:#fff8e1,stroke:#f57f17,stroke-width:2px,color:#e65100
    classDef retake fill:#ffebee,stroke:#c62828,stroke-width:2px,color:#b71c1c
    classDef done fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20

    class TW,OPT_A,OPT_B,FEB_A,FEB_B exam
    class D_TW,SCELTA,D_FEB decision
    class TW_FAIL,FEB_REC,MAR_REC retake
    class FINE done


```
