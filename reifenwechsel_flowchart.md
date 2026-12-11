# Reifenwechsel mit beschädigter Felge - Flowchart

```mermaid
flowchart TD
    A["Start: Reifenwechsel"] --> B["Alte Reifen entfernen"]
    B --> C{"Felge beschädigt?"}
    C -->|Nein| D["Neue Reifen montieren"]
    C -->|Ja| E{"Felge zu beschädigt<br/>für Reifenmontage?"}
    
    E -->|Nein<br/>leichte Beschädigungen| F["Kundin kontaktieren<br/>(Reparatur optional)"]
    E -->|Ja<br/>stark beschädigt| G["Kundin kontaktieren<br/>(Reparatur/Ersatz ZWINGEND)"]
    
    F --> H{"Felge reparieren?"}
    H -->|Ja| I["Felgenreparatur durchführen"]
    H -->|Nein| J["Reifen NOT montierbar!<br/>Velo funktioniert nicht"]
    
    G --> K{"Reparatur oder<br/>Felge ersetzen?"}
    K -->|Reparatur| L["Felgenreparatur durchführen"]
    K -->|Neue Felge| M["Felge ersetzen"]
    
    I --> N["Neue Reifen montieren"]
    L --> N
    M --> N
    
    D --> O["Velo bereit zur Abholung"]
    N --> O
    
    J --> P["Velo NICHT bereit<br/>Kundin muss Entscheidung treffen"]
    
    O --> Q["Kundin benachrichtigen<br/>Velo abholen"]
    P --> Q
    
    Q --> END["Ende"]


    
    
    style A fill:#4CAF50,color:#fff,stroke:#2E7D32,stroke-width:2px
    style E fill:#FF9800,color:#fff,stroke:#E65100,stroke-width:2px
    style G fill:#FF6B6B,color:#fff,stroke:#C92A2A,stroke-width:2px
    style J fill:#D32F2F,color:#fff,stroke:#B71C1C,stroke-width:2px
    style P fill:#D32F2F,color:#fff,stroke:#B71C1C,stroke-width:2px
    style O fill:#2196F3,color:#fff,stroke:#1565C0,stroke-width:2px
    style END fill:#4CAF50,color:#fff,stroke:#2E7D32,stroke-width:2px
    style H fill:#FFC107,color:#000,stroke:#F57F17,stroke-width:2px
    style K fill:#FFC107,color:#000,stroke:#F57F17,stroke-width:2px
```

## Erklärung der Schritte:

1. **Start des Reifenwechsels** - Standard-Prozess
2. **Prüfung der Felge** - Mechanikerinnen-Kontrolle
3. **Beschädigte Felge entdeckt** - Problem erkannt
4. **Kundin kontaktieren** - Kommunikation über zusätzliche Reparatur notwendig
5. **Entscheidung der Kundin** - Zustimmen oder nicht
6. **Auführung entsprechend Entscheidung**:
   - Wenn JA: Felgenreparatur durchführen + neue Reifen montieren
   - Wenn NEIN: Nur neue Reifen montieren (Felge bleibt wie sie ist)
7. **Finale Benachrichtigung** - Kundin abholen lassen

Dieser Flowchart zeigt die Entscheidungspunkte und Alternative, die in dieser realistischen Werkstatt-Situation entstehen.
