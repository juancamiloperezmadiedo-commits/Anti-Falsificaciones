graph TD
    %% --- INICIO DEL PROCESO ---
    Start([Inicio: Recepción de Notificación]) --> Triage[Triaje y Evaluación de Riesgo]
    
    %% FASE 1: DETECCIÓN
    Triage --> RiskCheck{¿Hay Riesgo <br>para el Paciente?}
    
    RiskCheck -- Sí (Evento Adverso) --> PV[Notificar a Farmacovigilancia <br>(Prioridad Alta)]
    RiskCheck -- No (Solo Sospecha) --> LogCase[Registro en Sistema Central]
    PV --> LogCase
    
    %% FASE 2: ANÁLISIS
    LogCase --> Sample[Recolección de Muestra <br>(Cadena de Custodia - Seguridad)]
    Sample --> Lab[Análisis Técnico y Forense <br>(Laboratorio de Calidad)]
    
    %% PUNTO DE DECISIÓN CRÍTICO
    Lab --> Decision{¿Dictamen de <br>Calidad?}
    
    Decision -- Producto Genuino --> QualityIssue[Transferir a Proceso de <br>Quejas de Calidad]
    QualityIssue --> EndGenuine([Fin del Caso Seguridad])
    
    Decision -- FALSIFICADO / ADULTERADO --> Crisis[🔴 ACTIVAR COMITÉ DE CRISIS]
    
    %% FASE 3: INVESTIGACIÓN Y CONTENCIÓN (Paralelo)
    Crisis --> Invest[Investigación de Campo <br>e Inteligencia (Seguridad)]
    Crisis --> Block[Cuarentena de Inventarios <br>Relacionados (Logística)]
    Crisis --> LegalPrep[Evaluación Jurídica <br>y Propiedad Intelectual (Legal)]
    
    %% FASE 4: EJECUCIÓN
    Invest & Block & LegalPrep --> ActionReady{¿Evidencia <br>Accionable?}
    
    ActionReady -- No --> Invest
    ActionReady -- Sí --> Enforcement[Acción Policial / Legal <br>(Redadas - Incautaciones)]
    
    Enforcement --> Regulatory[Notificación a Entes <br>Reguladores (FDA/INVIMA/EMA)]
    Regulatory --> Comms[Comunicación Reactiva <br>(Si es necesario)]
    
    %% CIERRE
    Enforcement --> Destruction[Destrucción Fiscalizada]
    Destruction --> CAPA[Acciones Correctivas (CAPA) <br>y Cierre de Caso]
    
    CAPA --> End([Fin del Proceso])

    %% --- ESTILOS VISUALES ---
    classDef critical fill:#ff4d4d,stroke:#333,stroke-width:2px,color:white;
    classDef decision fill:#ffcd29,stroke:#333,stroke-width:2px;
    classDef process fill:#e1f5fe,stroke:#0277bd,stroke-width:1px;
    classDef terminator fill:#c8e6c9,stroke:#2e7d32,stroke-width:2px;

    class Crisis,RiskCheck,Decision,ActionReady critical;
    class Start,End,EndGenuine terminator;
    class Triage,LogCase,Sample,Lab,Invest,Block,LegalPrep,Enforcement,Regulatory,Destruction,CAPA process;
