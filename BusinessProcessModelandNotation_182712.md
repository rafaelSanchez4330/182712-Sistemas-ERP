### Rafael Sánchez Saucedo

```mermaid
%%{init: {'flowchart': {'curve': 'stepBefore', 'nodeSpacing': 50, 'rankSpacing': 70}}}%%
flowchart LR
    %% Nodos principales
    Start(("✉️"))
    Timer((("🕒")))
    Task1("<b>Verificar el estado<br/>del grupo de trabajo</b>")
    Gateway{"<b>¿Grupo de<br/>trabajo<br/>continúa<br/>activo?</b>"}
    Task2("<b>[Enviar]<br/>Enviar lista<br/>actual de<br/>asuntos</b>")
    
    %% Nodos inferiores
    EndNode((" "))
    DataObj[/"📄<br/><b>Lista de<br/>asuntos</b>"\]

    %% Etiquetas externas debajo de los círculos
    StartLabel["<b>Grupo de<br/>trabajo activo</b>"]
    TimerLabel["<b>Viernes<br/>6 PM</b>"]

    %% 1. Bucle declarado primero para que pase por ARRIBA
    Task2 --> Timer

    %% 2. Flujo central recto
    Start --> Timer
    Timer --> Task1
    Task1 --> Gateway
    Gateway -- "<b>/ &nbsp; Sí</b>" --> Task2

    %% 3. Flujo "No" hacia ABAJO
    Gateway -- "<b>No</b>" --> EndNode

    %% 4. Alineaciones invisibles y asociación de datos
    Start ~~~ StartLabel
    Timer ~~~ TimerLabel
    EndNode ~~~ DataObj
    DataObj -.-> Task2

    %% Estilos exactos al diagrama original
    classDef startStyle fill:#38cc00,stroke:#000,stroke-width:2px,color:#000
    classDef timerStyle fill:#f5c281,stroke:#000,stroke-width:2px,color:#000
    classDef taskStyle fill:#ffcd00,stroke:#000,stroke-width:2px,color:#000,rx:8px,ry:8px
    classDef gwStyle fill:#38cc00,stroke:#000,stroke-width:2px,color:#000
    classDef endStyle fill:#f27979,stroke:#000,stroke-width:2px,color:#000
    classDef docStyle fill:#ffffff,stroke:#000,stroke-width:1.5px,color:#000
    classDef labelStyle fill:none,stroke:none

    class Start startStyle
    class Timer timerStyle
    class Task1,Task2 taskStyle
    class Gateway gwStyle
    class EndNode endStyle
    class DataObj docStyle
    class StartLabel,TimerLabel labelStyle
```