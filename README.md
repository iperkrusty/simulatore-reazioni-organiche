# Simulatori di Chimica Organica & Eserciziario Semestre Filtro

Portale didattico interattivo in HTML5 standalone per lo studio dei meccanismi di Chimica Organica e per la preparazione agli esami universitari del **Semestre Filtro** (Medicina e Chirurgia, Odontoiatria, Veterinaria), pubblicato su GitHub Pages:

👉 **Portale principale:** https://iperkrusty.github.io/simulatore-reazioni-organiche/  
👉 **Eserciziario & Simulatore Semestre Filtro:** https://iperkrusty.github.io/simulatore-reazioni-organiche/eserciziario_semestre_filtro.html  
👉 **Simulatore di Nomenclatura Chimica:** https://iperkrusty.github.io/simulatore-reazioni-organiche/simulatore_nomenclatura.html  
👉 **Simulatore Acidi, Basi, Idrolisi & Tamponi:** https://iperkrusty.github.io/simulatore-reazioni-organiche/simulatore_acidi_basi_tamponi.html  
👉 **Simulatore Elettrochimica & Reazioni REDOX:** https://iperkrusty.github.io/simulatore-reazioni-organiche/simulatore_elettrochimica_redox.html

---

## 🎓 Eserciziario & Simulatore Esame Semestre Filtro (`eserciziario_semestre_filtro.html`)

Banca dati strutturata di **688 quesiti commentati** (**474 di Chimica e Propedeutica Biochimica** + **214 di Biologia e Genetica**) mappati sulle **14 Unità Didattiche ufficiali del Syllabus MUR 2025/2026**:

- **Estrazione mirata per Argomento e Tipologia:**
  - Filtro per disciplina (*Chimica e Propedeutica Biochimica*, *Biologia e Genetica*, o entrambe), per singole **Unità Didattiche (UD1–UD7)** e per **sotto-argomento specifico**.
  - Filtro per **formato ministeriale**: *Quesiti a Risposta Multipla (5 opzioni A–E)* e *Quesiti a Completamento (parola/valore mancante)*.
  - Filtro per **tipologia funzionale**: *Teoria & Meccanismi*, *Calcolo, Stechiometria & Genetica Quantitativa*, *Strutture, Nomenclatura & Reattività*, *Applicazione Biomedica, Clinica & Sperimentale*.
  - Feedback selezionabile: *correzione immediata quesito per quesito* oppure *correzione a fine scheda*.
- **Generatore di Prove Bilanciate & Simulazioni Ufficiali MUR:**
  - **Prova Combinata Bilanciata Chimica + Biologia (62 quesiti, 90 min):** 31 Chimica (15 Multipla + 16 Completamento) + 31 Biologia (15 Multipla + 16 Completamento), stratificati automaticamente in proporzione ai CFU ministeriali di ciascuna Unità Didattica.
  - **Simulazione Ufficiale Singola Disciplina (31 quesiti, 45 min):** Esame completo di Chimica o di Biologia con soglia ministeriale `18/30`.
  - **Costruttore di Prova Personalizzata:** scelta libera del numero di quesiti (10–62), bilanciamento tra le discipline, rapporto Multipla/Completamento, timer e criterio di punteggio.
- **Correzione Automatica & Analisi Didattica:**
  - Calcolo ufficiale MUR (`+1,00` risposta esatta, `−0,10` risposta errata, `0,00` risposta omessa) con verifica separata del superamento della soglia `18/30` per ciascuna disciplina.
  - Valutazione intelligente delle risposte a completamento (case-insensitive, gestione automatica di accenti, pedici/apici chimici, virgola/punto decimale, notazione scientifica e varianti terminologiche).
  - Spiegazione teorica e risolutiva completa per ogni quesito, collegamento diretto ai **Simulatori di Reazioni Organiche** sui quesiti di reattività organica, stampa scheda in PDF e salvataggio locale delle statistiche e dei quesiti da ripassare.

- **Espansione & Rigenerazione da Ulteriori Fonti (`➕ Fonti & Rigenera`):**
  - Importazione diretta nel browser di file **`.csv`**, **`.json`** e **`.txt`**, incollaggio di nuovi quesiti o inserimento manuale, con esportazione 1-clic del file `banca_dati_semestre_filtro.js` aggiornato.
  - Pipeline locale (`RIGENERA_BANCA_DATI.bat` + `scripts/rigenera_banca_dati.py` + `fonti_config.json`) per aggiungere intere cartelle di nuove fonti (inclusi PDF) e rigenerare automaticamente la banca dati.

---

## ⚡ Simulatore Elettrochimica & Reazioni REDOX (`simulatore_elettrochimica_redox.html`)
- **Cella Galvanica (Pila) & Potenziale `E°`:** scelta libera di due metalli/semicelle con schema SVG dinamico, determinazione automatica di Anodo (`−`) e Catodo (`+`), calcolo di `ΔE°`, `ΔG°`, `log K_eq`, notazione IUPAC ed equazione di Nernst a 25 °C.
- **Elettrolisi (Teoria & Pratica):** confronto completo Pila vs. Cella Elettrolitica, sali fusi vs. soluzioni acquose (cloro-soda, Hall-Héroult, raffinazione Cu, galvanostegia) e calcolatore interattivo delle **Leggi di Faraday** (carica `Q`, moli di `e⁻`, massa depositata in g e volumi di gas a STP/25 °C).
- **Bilanciamento REDOX (Metodo delle Semi-Reazioni):** svolgimento guidato in 6 passaggi (ambiente acido `H⁺` e basico `OH⁻`), con breve confronto rispetto al metodo della variazione del N.O.
- **Palestra interattiva, Verifica automatica (in `/10` e `/30`) e Tavola ricercabile dei Potenziali Standard `E°`.**

---

## 🧪 Simulatore Acidi, Basi, Idrolisi Salina & Soluzioni Tampone (`simulatore_acidi_basi_tamponi.html`)
- **Parte 1 — pH e pOH di Acidi e Basi (Forti e Deboli):** calcolo di pH, pOH, `[H₃O⁺]`, `[OH⁻]`, grado di dissociazione `α`, controllo automatico della regola del 5% (equazione quadratica esatta) e gestione delle soluzioni molto diluite (`10⁻⁸ M`).
- **Parte 2 — Idrolisi Salina:** classificazione e calcolo passo-passo del pH per **sali con idrolisi acida**, **idrolisi basica** e **idrolisi neutra** (`Kᵢ = K_w / K_b` e `Kᵢ = K_w / K_a`).
- **Parte 3 — Soluzioni Tampone & Tampone del Sangue:** equazione di Henderson-Hasselbalch per tamponi acidi, basici e fisiologici (`H₂CO₃/HCO₃⁻`, `H₂PO₄⁻/HPO₄²⁻`), simulazione dell'aggiunta di `HCl` o `NaOH` con confronto rispetto all'acqua pura, e approfondimento su acidosi/alcalosi respiratoria.
- **Palestra parametrica, Verifica automatica (in `/10` e `/30`) e Tavole `Kₐ` / `K_b` a 25 °C.**

---

## 🏷️ Simulatore di Nomenclatura Chimica (`simulatore_nomenclatura.html`)
- **Costruttore & Analizzatore interattivo:** genera formule bilanciate con la regola dell'incrocio e il bilanciamento delle cariche (ossidi basici, anidridi, perossidi, idruri, idracidi, idrossidi, ossiacidi, sali binari, sali ternari e sali acidi/idrogenosali) mostrando **Tradizionale**, **IUPAC** e applicazioni biomediche.
- **Palestra interattiva:** allenamento su *Formula → Nome*, *Nome → Formula*, *Calcolo del Numero di Ossidazione* e *Classificazione*, sia a scelta multipla sia a scrittura libera con correzione automatica.
- **Verifiche automatiche:** generazione di schede complete (es. 32 quesiti Tradizionale 16 F→N + 16 N→F, 20 IUPAC, 20 composti biomedici) con voto automatico in `/10` e `/30` e stampa PDF.
- **Tavole di riferimento:** mappa dicotomica, regole prefissi/suffissi e tabella completa dei cationi e anioni poliatomici.

---

## ⚗️ Simulatori di Meccanismi di Chimica Organica

### 1. Sostituzione Nucleofila & Eliminazione (`simulatore_sn_e.html`)
- Analisi competitiva tra **Sₙ1**, **Sₙ2**, **E1** ed **E2** sugli alogenuri alchilici.
- Valutazione di substrato, nucleofilo/base, solvente (polare protico vs aprotico) e temperatura.
- Visualizzazione di stereochimica, regioselettività (Zaitsev / Hofmann), frecce curve e profilo energetico ΔG.

### 2. Sostituzione Elettrofila Aromatica — SₑAr (`simulatore_sear_benzene.html`)
- Simulazione su benzene e derivati fino a 4 sostituenti con formula topologica.
- Scelta di reattivo e catalizzatore (inclusi `AlCl₃` per clorurazione, `AlBr₃` per bromurazione, `FeCl₃` / `FeBr₃` per Friedel-Crafts).
- Previsione di attivazione/disattivazione e orientazione *orto / meta / para*.

### 3. Alcani, Alcheni, Carbonili & Acidi (`simulatore_organica.html`)
- **Alcani e Cicloalcani:** sostituzione radicalica (`Cl₂` / `Br₂` con luce UV) e deidrogenazione catalitica endotermica (`Pt` / `Cr₂O₃` ad alta temperatura).
- **Alcheni:** addizione elettrofila (`HX`, Markovnikov), idratazione e idrogenazione catalitica.
- **Alcoli, Aldeidi e Chetoni:** ossidazione (PCC, saggio di Tollens), riduzione (`NaBH₄`), addizione nucleofila (`HCN`, alcoli → acetali, ammine → immine) e condensazione aldolica.
- **Acidi Carbossilici e Derivati:** sintesi di cloruri acilici (`SOCl₂`), sostituzione nucleofila acilica, esterificazione di Fischer, saponificazione, riduzione controllata (`DIBAL-H`), Hell-Volhard-Zelinsky e condensazione di Claisen.

---

## Utilizzo locale
Tutti i file sono applicazioni web statiche autonome (zero dipendenze esterne): è sufficiente aprire `index.html` o `eserciziario_semestre_filtro.html` in un qualsiasi browser moderno.
