# Rafael Sánchez Saucedo 182712

```mermaid 
%%{init: {
  "theme": "base",
  "themeVariables": {
    "fontFamily": "Arial, sans-serif",
    "fontSize": "12px"
  }
}}%%

block

columns 12

%% =========================================================
%% FILA 1
%% Customer Equipment Card / Service / AP-AR / Cash
%% =========================================================

space:4
CEC["Customer<br/>Equipment Card"]
SCALL["Service Call"]
SCONT["Service Contract"]
SBILL["Service Billing"]
space
APAR["AP / AR"]
CASH["Cash<br/>Management"]
space

%% =========================================================
%% FILA 2
%% Item Master
%% =========================================================

space:4
IM["Item Master"]
space:7

%% =========================================================
%% FILA 3
%% Activities / Warehouse / Reconciliation
%% =========================================================

ACT["Activities"]
space:3
WM["Warehouse<br/>Management"]
space:6
REC["Reconciliation"]

%% =========================================================
%% FILA 4 - SALES
%% =========================================================

CUS["Customer"]
OPP["Opportunity"]
PRI["Pricing"]
SQUO["Sales<br/>Quotation"]
SO["Sales Order"]
space
DN["Delivery Note"]
space
ARINV["AR Invoice"]
space
INPAY["Incoming<br/>Payments"]
space

%% =========================================================
%% FILA 5 - PURCHASING
%% =========================================================

LEAD["Lead"]
PRQ["Purchase<br/>Request"]
space
PQUO["Purchase<br/>Quotation"]
PO["Purchase Order"]
space
GRPO["Goods Receipt<br/>PO"]
space
APINV["AP Invoice"]
space
OUTPAY["Outgoing<br/>Payments"]
FINREP["Financial<br/>Reporting"]

%% =========================================================
%% FILA 6 - PRODUCTION
%% =========================================================

SUP["Supplier"]
space
SOUR["Sourcing"]
space
PROD["Production<br/>Order"]
space
ITP["Issue to<br/>Production"]
space
RFP["Receipt from<br/>Production"]
space:2
PRODREP["Product<br/>Reporting"]

%% =========================================================
%% FILA 7
%% Business Partner Master / Journal Entries
%% =========================================================

BPM["Business Partner<br/>Master"]
space:5
JE["Journal<br/>Entries"]
space:5

%% =========================================================
%% FILA 8 - REPORTING / PLANNING
%% =========================================================

space:2
MRP["Material<br/>Requirements<br/>Planning"]
space
DP["Demand<br/>Planning"]
BACK["Backorder<br/>Reporting"]
IAR["Inventory Audit<br/>Report"]
space
ABR["Account Balances<br/>Report"]
space:3

%% =========================================================
%% FILA 9 - FINANCE
%% =========================================================

space:2
COA["Chart of<br/>Accounts"]
GLACC["General Ledger<br/>Accounts"]
GLDET["G/L Account<br/>Determination"]
COST["Cost<br/>Accounting"]
space:6

%% =========================================================
%% FILA 10
%% Bill of Materials
%% =========================================================

space:2
BOM["Bill of<br/>Materials"]
space:9


%% =========================================================
%% CRM / SRM
%% =========================================================

ACT --> CUS
CUS --> LEAD
LEAD --> SUP
SUP --> BPM

CUS --> CEC
LEAD --> OPP

CUS --> OPP
OPP --> PRI
PRI --> SQUO
SQUO --> SO

SUP --> PQUO
PQUO --> PO


%% =========================================================
%% SALES
%% =========================================================

SO --> DN
DN --> ARINV
ARINV --> INPAY


%% =========================================================
%% PURCHASING
%% =========================================================

PRQ --> PQUO
PO --> GRPO
GRPO --> APINV
APINV --> OUTPAY
SOUR --> PO


%% =========================================================
%% SERVICE
%% =========================================================

CEC --> SCALL
SCALL --> SCONT
SCONT --> SBILL
SBILL --> ARINV


%% =========================================================
%% INVENTORY / CORE
%% =========================================================

PRI --> IM

CEC --> IM
IM --> WM
WM --> SO
SO --> PO
PO --> PROD
PROD --> DP

BOM --> DP
DP --> BACK


%% =========================================================
%% OPERATIONAL POSTINGS
%% =========================================================

DN --> JE
GRPO --> JE
ITP --> JE


%% =========================================================
%% PRODUCTION
%% =========================================================

BOM --> MRP
MRP --> SOUR
PROD --> ITP
ITP --> RFP
RFP --> PRODREP


%% =========================================================
%% REPORTING
%% =========================================================

PROD --> BACK
BACK --> IAR
ITP --> IAR
IAR --> ABR
RFP --> ABR
ABR --> PRODREP
PRODREP --> FINREP


%% =========================================================
%% FINANCE
%% =========================================================

COA --> GLACC
GLACC --> GLDET
GLDET --> COST
COST --> JE

JE --> RFP
RFP --> ARINV

ARINV --> APAR
APAR --> CASH

CASH --> REC
REC --> FINREP

CASH --> INPAY
CASH --> OUTPAY


%% =========================================================
%% COLORES DIRECTOS DE NODOS
%% =========================================================


%% =========================================================
%% CRM / SRM - VERDE
%% =========================================================

style ACT fill:#45B823,stroke:#2D8615,stroke-width:2px,color:#ffffff
style CUS fill:#45B823,stroke:#2D8615,stroke-width:2px,color:#ffffff
style LEAD fill:#45B823,stroke:#2D8615,stroke-width:2px,color:#ffffff
style SUP fill:#45B823,stroke:#2D8615,stroke-width:2px,color:#ffffff
style BPM fill:#45B823,stroke:#2D8615,stroke-width:2px,color:#ffffff
style OPP fill:#45B823,stroke:#2D8615,stroke-width:2px,color:#ffffff


%% =========================================================
%% SERVICE - AMARILLO
%% =========================================================

style CEC fill:#FFF500,stroke:#D9CF00,stroke-width:2px,color:#333333
style SCALL fill:#FFF500,stroke:#D9CF00,stroke-width:2px,color:#333333
style SCONT fill:#FFF500,stroke:#D9CF00,stroke-width:2px,color:#333333
style SBILL fill:#FFF500,stroke:#D9CF00,stroke-width:2px,color:#333333


%% =========================================================
%% SALES - NARANJA
%% =========================================================

style PRI fill:#FF9700,stroke:#D87F00,stroke-width:2px,color:#ffffff
style SQUO fill:#FF9700,stroke:#D87F00,stroke-width:2px,color:#ffffff
style SO fill:#FF9700,stroke:#D87F00,stroke-width:2px,color:#ffffff
style DN fill:#FF9700,stroke:#D87F00,stroke-width:2px,color:#ffffff


%% =========================================================
%% INVENTORY - GRIS
%% =========================================================

style IM fill:#8D8D8D,stroke:#666666,stroke-width:2px,color:#ffffff
style WM fill:#8D8D8D,stroke:#666666,stroke-width:2px,color:#ffffff
style DP fill:#8D8D8D,stroke:#666666,stroke-width:2px,color:#ffffff


%% =========================================================
%% PURCHASING - AZUL
%% =========================================================

style PRQ fill:#1096D0,stroke:#0876A7,stroke-width:2px,color:#ffffff
style PQUO fill:#1096D0,stroke:#0876A7,stroke-width:2px,color:#ffffff
style PO fill:#1096D0,stroke:#0876A7,stroke-width:2px,color:#ffffff
style GRPO fill:#1096D0,stroke:#0876A7,stroke-width:2px,color:#ffffff
style APINV fill:#1096D0,stroke:#0876A7,stroke-width:2px,color:#ffffff


%% =========================================================
%% PRODUCTION - MORADO
%% =========================================================

style BOM fill:#60076C,stroke:#42044B,stroke-width:2px,color:#ffffff
style MRP fill:#60076C,stroke:#42044B,stroke-width:2px,color:#ffffff
style SOUR fill:#60076C,stroke:#42044B,stroke-width:2px,color:#ffffff
style PROD fill:#60076C,stroke:#42044B,stroke-width:2px,color:#ffffff
style ITP fill:#60076C,stroke:#42044B,stroke-width:2px,color:#ffffff
style RFP fill:#60076C,stroke:#42044B,stroke-width:2px,color:#ffffff


%% =========================================================
%% REPORTING - MAGENTA
%% =========================================================

style BACK fill:#D968E8,stroke:#B44FC3,stroke-width:2px,color:#ffffff
style IAR fill:#D968E8,stroke:#B44FC3,stroke-width:2px,color:#ffffff
style ABR fill:#D968E8,stroke:#B44FC3,stroke-width:2px,color:#ffffff
style PRODREP fill:#D968E8,stroke:#B44FC3,stroke-width:2px,color:#ffffff


%% =========================================================
%% FINANCE - ROJO
%% =========================================================

style COA fill:#FF1010,stroke:#CC0000,stroke-width:2px,color:#ffffff
style GLACC fill:#FF1010,stroke:#CC0000,stroke-width:2px,color:#ffffff
style GLDET fill:#FF1010,stroke:#CC0000,stroke-width:2px,color:#ffffff
style COST fill:#FF1010,stroke:#CC0000,stroke-width:2px,color:#ffffff
style JE fill:#FF1010,stroke:#CC0000,stroke-width:2px,color:#ffffff
style ARINV fill:#FF1010,stroke:#CC0000,stroke-width:2px,color:#ffffff
style APAR fill:#FF1010,stroke:#CC0000,stroke-width:2px,color:#ffffff
style CASH fill:#FF1010,stroke:#CC0000,stroke-width:2px,color:#ffffff
style INPAY fill:#FF1010,stroke:#CC0000,stroke-width:2px,color:#ffffff
style OUTPAY fill:#FF1010,stroke:#CC0000,stroke-width:2px,color:#ffffff
style REC fill:#FF1010,stroke:#CC0000,stroke-width:2px,color:#ffffff
style FINREP fill:#FF1010,stroke:#CC0000,stroke-width:2px,color:#ffffff


```
