# 🦅 Falcon-8 — Processador de 8 bits em Logisim

LINK do VIDEO https://www.youtube.com/watch?v=HMboNWyEhqY

> **Disciplina:** Arquitetura e Organização de Computadores  
> **Ferramenta:** Logisim-evolution v4.1.0  
> **Arquivo principal:** `falcon8_correto.circ`

---

## 📋 Objetivo do Projeto

Implementar um **processador de 8 bits completo** (Falcon-8) em Logisim-evolution, capaz de executar um programa assembly que simula um **Sistema de Frenagem Inteligente (SFI)** para veículos autônomos.

O processador deveria:
1. Ler valores de sensores da memória (distância, velocidade)
2. Comparar com limites de segurança
3. Decidir o nível de frenagem: **Normal (0)**, **Alerta (1)** ou **Emergência (2)**
4. Escrever o resultado nos endereços de saída da memória

---

## 🏗️ Arquitetura do Processador

O Falcon-8 é um processador de **ciclo único** com os seguintes módulos:

```
┌─────┐    ┌─────┐    ┌─────┐    ┌──────┐    ┌─────┐    ┌─────┐    ┌────┐
│  UF │───▶│  UD │───▶│  UC │───▶│  BR  │───▶│ ULA │───▶│ MEM │───▶│ WB │
└─────┘    └─────┘    └─────┘    └──────┘    └─────┘    └─────┘    └────┘
Fetch     Decode    Controle   Registr.      ULA      Memória   Write-Back
```

| Módulo | Função | Componentes |
|--------|--------|-------------|
| **UF** | Instruction Fetch — mantém o PC e busca instrução na ROM | PC_Reg (8b), Instr_ROM (256×16b), Adder+1 |
| **UD** | Instruction Decode — divide a instrução de 16 bits nos campos | 3× Splitter |
| **UC** | Unidade de Controle — ROM que mapeia opcode → sinais de controle | ROM (16×16b), 4× Splitter |
| **BR** | Banco de Registradores — R0..R7 de 8 bits | 7× Register, Decoder 3→8, 7× AND Gate, 2× MUX 8:1 |
| **ULA** | Unidade Lógica e Aritmética — 7 operações de 8 bits | Adder, Subtractor, AND/OR Gate, Comparator, Shifter, MUX 8:1 |
| **ULA_Ctrl** | Traduz ALUOp + funct → sinal de controle da ULA | MUX 8:1 |
| **MEM** | Memória de dados — leitura/escrita em 256 endereços | *(ver problemas abaixo)* |
| **main** | Datapath integrado — conecta todos os módulos | 124 túneis, 7× MUX, lógica de branch |

---

## 📐 Formato de Instrução — 16 bits

```
 15    12 | 11   9 | 8    6 | 5    3 | 2    0
┌─────────┬────────┬────────┬────────┬────────┐
│ opcode  │ fieldA │ fieldB │ fieldC │ funct  │
│  [4b]   │  [3b]  │  [3b]  │  [3b]  │  [3b]  │
└─────────┴────────┴────────┴────────┴────────┘

imm6     = bits[8:3]          → operando imediato 6 bits
addr_mem = (fieldC << 3) | funct → endereço absoluto de memória
offset9  = bits[8:2] + msb    → offset para branches (9 bits)
```

---

## 📖 Conjunto de Instruções (ISA)

| Op | Mnemônico | Sinais ativos | Operação |
|----|-----------|---------------|----------|
| `0` | ALU R-type | ALUOp=2, Rs2Sel=0 | `rA ← rB op(funct) rC` |
| `1` | LW absoluto | MemRead, RegWrite | `rA ← Mem[(fieldC<<3)\|funct]` |
| `2` | LW offset | MemRead, RegWrite, ALUSrc, MemToReg | `rA ← Mem[rB + funct]` |
| `3` | SW | MemWrite, Rs2Sel=2 | `Mem[rB + imm6] ← rA` |
| `4` | BEQ | Branch, IsB, ALUOp=1 | `se rA==0: PC ← PC + offset9` |
| `5` | BNE | Branch, IsB, BrType0 | `se rA!=0: PC ← PC + offset9` |
| `6` | JUMP | Jump, MemRead | `PC ← endereço absoluto` |
| `7` | ALU especial | RegWrite, ALUOp=3 | SLL / SRL via campo funct |
| `8` | BLT | Branch, IsB, BrType1 | `se rA<0: PC ← PC + offset9` |

### Operações da ULA (campo `funct`)

| funct | Operação | Expressão |
|-------|----------|-----------|
| `000` | ADD | A + B |
| `001` | SUB | A − B |
| `010` | OR  | A OR B |
| `011` | AND | A AND B |
| `100` | SLT | 1 se A < B, senão 0 |
| `101` | SLL | A << B[2:0] |
| `110` | SRL | A >> B[2:0] |
| `111` | *(não mapeado)* | resultado indefinido |

---

## 🗺️ Mapa de Memória — Sistema SFI

| Endereço | Nome | Tipo | Descrição |
|----------|------|------|-----------|
| `0x10` | DIST_ATUAL | Entrada | Distância do obstáculo (metros) |
| `0x11` | VEL_ATUAL | Entrada | Velocidade atual do veículo (km/h) |
| `0x12` | DIST_SEGURA | Entrada | Limite mínimo de segurança |
| `0x13` | VEL_MAX_PERMITIDA | Entrada | Velocidade máxima para a distância |
| `0x20` | CMD_FREIO | Saída | Comando para o atuador (0, 1 ou 2) |
| `0x21` | STATUS_SISTEMA | Saída | Status do sistema (0=Normal, 1=Alerta, 2=Emergência) |

---

## 🧠 Lógica do Programa (Assembly Falcon-8)

```asm
; Bloco Principal (PC 0x00–0x07) — Leitura + Decisão
LW  R1, Mem[0x10]        ; R1 = DIST_ATUAL
LW  R2, Mem[0x11]        ; R2 = VEL_ATUAL
LW  R3, Mem[0x12]        ; R3 = DIST_SEGURA
LW  R4, Mem[0x13]        ; R4 = VEL_MAX_PERMITIDA

SLT R6, R1, R3           ; R6 = (DIST_ATUAL < DIST_SEGURA) ? 1 : 0
BEQ R6, NORMAL           ; se distância OK → NORMAL

SLT R7, R4, R2           ; R7 = (VEL_MAX < VEL_ATUAL) ? 1 : 0
BEQ R7, ALERTA           ; se velocidade OK → ALERTA

; Bloco EMERGÊNCIA
LW  R7, #2
SW  R7, Mem[0x20]        ; CMD_FREIO = 2
SW  R7, Mem[0x21]        ; STATUS = 2
JUMP loop

; Bloco ALERTA
LW  R7, #1
SW  R7, Mem[0x20]        ; CMD_FREIO = 1
SW  R7, Mem[0x21]        ; STATUS = 1
JUMP loop

; Bloco NORMAL
LW  R7, #0
SW  R7, Mem[0x20]        ; CMD_FREIO = 0
SW  R7, Mem[0x21]        ; STATUS = 0
JUMP loop
```

---

## ✅ O que foi implementado corretamente

### Módulo UF — Instruction Fetch
- ✅ PC_Reg de 8 bits com reset assíncrono
- ✅ ROM de instruções (256 × 16 bits) endereçada pelo PC
- ✅ Adder que calcula PC+1 corretamente
- ✅ RST funcional — limpa o PC e reinicia a execução do endereço 0x00

### Módulo UD — Instruction Decode
- ✅ 3 Splitters que extraem corretamente os 7 campos da instrução
- ✅ Todos os campos mapeados via túneis nomeados para o datapath
- ✅ imm6, offset9 e addr_mem calculados corretamente

### Módulo UC — Unidade de Controle
- ✅ ROM de controle com 9 entradas (opcodes 0–8)
- ✅ 11 sinais de controle gerados: RegWrite, ALUSrc, MemRead, MemWrite, MemToReg, Branch, Jump, IsB, Rs2Sel, ALUOp, BranchType
- ✅ BEQ, BNE e BLT com tipos de branch distintos

### Módulo BR — Banco de Registradores
- ✅ 7 registradores de 8 bits (R1..R7) com write-enable individual
- ✅ R0 hardwired = 0 (constante 0x00, nunca alterado)
- ✅ Decoder 3→8 + AND com RegWrite garante escrita seletiva
- ✅ Leitura assíncrona de dois registradores simultâneos
- ✅ Reset síncrono limpa todos os registradores

### Módulo ULA
- ✅ 7 operações implementadas: ADD, SUB, OR, AND, SLT, SLL, SRL
- ✅ Flag Zero calculada (usada pelo BEQ)
- ✅ Flag Negativo calculada (usada pelo BLT)
- ✅ MUX 8:1 seleciona o resultado correto via ULACtrl

### Módulo ULA_Ctrl
- ✅ Tradução correta de ALUOp + funct → ULACtrl para todos os 7 casos
- ✅ MUX 8:1 com constantes mapeadas para cada funct

### Módulo main — Datapath
- ✅ 124 túneis nomeados conectando todos os módulos
- ✅ Lógica de branch completa (BEQ/BNE/BLT) com cálculo correto de branch_taken
- ✅ Sign-extend de imm6 (6→8 bits) e offset9 (9→8 bits)
- ✅ MUX de next_pc com 3 opções: PC+1, PC+branch, PC+jump
- ✅ Write-back MUX: seleciona entre ula_result, mem_data e pc_plus1 (JAL)

---

## ❌ O que está errado ou incompleto

### 🔴 Problema Crítico — Módulo MEM não é uma RAM real

**O que foi feito:**  
A memória de dados foi implementada como um **MUX com 4 constantes hardcoded**. O splitter usa apenas os 2 bits baixos do endereço para selecionar entre 4 valores fixos:

```
addr[1:0] = 00  →  0x02  (=2)
addr[1:0] = 01  →  0x3C  (=60)
addr[1:0] = 10  →  0x03  (=3)
addr[1:0] = 11  →  0x28  (=40)
```

**Consequências:**
- Os endereços `0x10`..`0x13` e `0x20`..`0x21` são **completamente ignorados**
- Não existe porta de escrita — a instrução `SW` não grava nada em lugar algum
- Os resultados (CMD_FREIO e STATUS) nunca são persistidos
- É impossível carregar diferentes valores de entrada para os casos de teste sem editar o XML do `.circ`

**Solução correta:**
```xml
<!-- Substituir toda a lógica de MUX+constantes por: -->
<comp lib="9" name="RAM">
  <a name="addrWidth" val="8"/>
  <a name="dataWidth" val="8"/>
</comp>
<!-- Conectar: addr ← maddr, ld ← MemRead, str ← MemWrite, din ← dado, dout → data_out -->
```

---

### 🔴 Problema Grave — Falta o caso ALERTA no programa

**O que foi feito:**  
O programa na ROM tem apenas 2 caminhos de saída: Emergência (saída=2) e Normal (saída=0). O Caso 3 dos testes exige saída=1 (Alerta) quando a distância está abaixo do limite MAS a velocidade está adequada.

**Lógica atual (incorreta):**
```
se DIST < DIST_SEG:
    → EMERGÊNCIA (não verifica velocidade separadamente)
senão:
    → NORMAL
```

**Lógica correta:**
```
se DIST < DIST_SEG:
    se VEL > VEL_MAX:
        → EMERGÊNCIA (saída = 2)
    senão:
        → ALERTA (saída = 1)   ← FALTANDO
senão:
    → NORMAL (saída = 0)
```

**Instruções a adicionar na ROM** (entre o bloco Emergência e o bloco Normal):
```asm
; Bloco ALERTA (inserir após BEQ R7, ALERTA)
LW  R7, #1
SW  R7, Mem[0x20]   ; hex: instrução SW com addr=(fieldC<<3)|funct = 0x20
SW  R7, Mem[0x21]   ; hex: instrução SW com addr = 0x21
JUMP loop
```

---

### 🟡 Problema Moderado — MemWrite não está conectado à MEM

**O que foi feito:**  
O sinal `MemWrite` é gerado corretamente pela UC para o opcode `SW` (op=3). No entanto, o módulo MEM atual não possui porta de escrita — o sinal chega ao main mas não vai a lugar algum.

**Solução:** Após substituir a MEM por RAM, conectar o sinal `MemWrite` à porta `str` (store) da RAM.

---

### 🟡 Problema Moderado — op=1 (LW_abs) com MemToReg=0

**O que foi feito:**  
A palavra de controle do opcode 1 (`0x0003`) tem `MemRead=1` e `RegWrite=1`, mas `MemToReg=0`. Isso significa que o dado escrito no registrador vem da **ULA**, não da memória — tornando o LW absoluto potencialmente incorreto.

**Solução:** Verificar se a palavra de controle deveria ser `0x0017` (igual ao opcode 2 = LW_off), que inclui `MemToReg=1`.

---

### 🟡 Problema Leve — R5 não carregado com VEL_MAX

**O que foi feito:**  
A instrução na posição PC=0x06 executa `SLT R7, R5, R2` para comparar VEL_MAX com VEL_ATUAL. Porém o registrador R5 nunca foi carregado com o valor de `VEL_MAX_PERMITIDA` — as instruções de carga (PC=0x00..0x03) todas leem o mesmo endereço `Mem[0x10]`.

**Causa:** Bug no encoding das instruções LW — o campo `addr_mem = (fieldC<<3)|funct` resulta em `0x10` para todas as 4 instruções de carga.

---

## 🧪 Casos de Teste — Resultados Esperados

| Caso | Cenário | 0x10 DIST | 0x11 VEL | 0x12 D_SEG | 0x13 V_MAX | 0x20 Freio | 0x21 Status | Situação |
|------|---------|-----------|----------|-----------|----------|------------|-------------|----------|
| 1 | Emergência — Colisão Iminente | 2 | 60 | 3 | 30 | **2** | **2** | Passa* |
| 2 | Normal — Via Livre | 50 | 40 | 3 | 60 | **0** | **0** | Passa* |
| 3 | Alerta — Dist. Crítica, Vel. OK | 2 | 20 | 3 | 30 | **1** | **1** | ❌ Falta ALERTA |
| 4 | Limite Exato — dist == dist_seg | 3 | 30 | 3 | 40 | **0** | **0** | Passa* |
| 5 | Alta Velocidade — Dist. OK | 30 | 80 | 3 | 50 | **0** | **0** | Passa* |

> *\*Passa logicamente, mas os valores de saída não são persistidos na MEM atual.*

### Como testar manualmente (workaround)

Enquanto a MEM não for substituída por RAM, edite os 4 valores hardcoded no XML do `.circ`:

```xml
<!-- Buscar e substituir no bloco <circuit name="MEM"> -->
<a name="value" val="0x02"/>   <!-- ← DIST_ATUAL  (endereço 0x10) -->
<a name="value" val="0x3c"/>   <!-- ← VEL_ATUAL   (endereço 0x11) -->
<a name="value" val="0x03"/>   <!-- ← DIST_SEGURA (endereço 0x12) -->
<a name="value" val="0x28"/>   <!-- ← VEL_MAX      (endereço 0x13) -->
```

| Caso | 0x10 | 0x11 | 0x12 | 0x13 |
|------|------|------|------|------|
| 1 Emergência | `0x02` | `0x3c` | `0x03` | `0x1e` |
| 2 Normal     | `0x32` | `0x28` | `0x03` | `0x3c` |
| 3 Alerta     | `0x02` | `0x14` | `0x03` | `0x1e` |
| 4 Limite     | `0x03` | `0x1e` | `0x03` | `0x28` |
| 5 Alta Vel   | `0x1e` | `0x50` | `0x03` | `0x32` |

---

## 🔧 Plano de Correção (ordem de prioridade)

### 1. Substituir MEM por RAM real
No Logisim: clique com botão direito no módulo MEM → editar o circuito interno → remover o bloco de MUX+constantes → adicionar componente **Memory → RAM** com `addrWidth=8` e `dataWidth=8` → conectar as portas.

### 2. Conectar MemWrite à RAM
No circuito `main`: o sinal `MemWrite` já existe — conectá-lo à nova porta `str` da RAM via túnel.

### 3. Corrigir as instruções de carga na ROM
As instruções LW nos endereços PC=0x01, 0x02, 0x03 deveriam carregar de `0x11`, `0x12`, `0x13` respectivamente. Corrigir o encoding dos campos `fieldC` e `funct` na ROM de instruções.

### 4. Adicionar o bloco ALERTA
Inserir 4 instruções entre o bloco de Emergência (PC=0x0B) e o bloco Normal:
- `LW R7, #1` → carregar o código 1 (alerta)
- `SW R7, Mem[0x20]` → gravar CMD_FREIO
- `SW R7, Mem[0x21]` → gravar STATUS
- `JUMP loop`

### 5. Corrigir palavra de controle do op=1
Alterar a ROM da UC: entrada `1` de `0x0003` para `0x0017` (adiciona `ALUSrc` e `MemToReg`).

---

## 📁 Estrutura do Repositório

```
falcon8/
├── falcon8_correto.circ          # Arquivo principal do Logisim
├── README.md                     # Este documento
└── testes/
    ├── caso1_emergencia.circ     # MEM pré-carregada: dist=2, vel=60
    ├── caso2_normal.circ         # MEM pré-carregada: dist=50, vel=40
    ├── caso3_alerta.circ         # MEM pré-carregada: dist=2, vel=20
    ├── caso4_limite.circ         # MEM pré-carregada: dist=3, vel=30
    └── caso5_alta_vel.circ       # MEM pré-carregada: dist=30, vel=80
```

---

## 🚀 Como Executar

1. Instalar [Logisim-evolution v4.1.0](https://github.com/logisim-evolution/logisim-evolution/releases)
2. Abrir o arquivo `falcon8_correto.circ`
3. Navegar para o circuito `main` no painel esquerdo
4. Inicializar: colocar `RST=1` → `Simulate > Tick Once` → `RST=0`
5. Executar: `Simulate > Auto-Tick Enabled` (frequência recomendada: 4 Hz)
6. Observar as saídas: `obs_pc`, `obs_resultado`, `obs_wb`, `obs_branch`

---

## 📊 Resumo do Status

| Módulo | Status | Descrição |
|--------|--------|-----------|
| UF | ✅ OK | Fetch, PC, ROM funcionando |
| UD | ✅ OK | Decode correto dos 7 campos |
| UC | ✅ OK | 9 opcodes, 11 sinais de controle |
| BR | ✅ OK | R0..R7, decoder, reset |
| ULA | ✅ OK | 7 operações, flags Zero/Negativo |
| ULA_Ctrl | ✅ OK | Tradução ALUOp+funct correta |
| MEM | ❌ ERRO | ROM hardcoded — sem escrita real |
| main | ⚠️ PARCIAL | Datapath conectado; MemWrite desconectado; falta ALERTA |

**Score estimado:** 4 de 5 casos de teste passam na lógica, mas nenhum produz saída persistida na memória devido ao problema crítico da MEM.
