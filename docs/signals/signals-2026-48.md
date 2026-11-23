---
layout: post
title: "Slabé signály — týden 48/2026"
date: 2026-11-23
category: signals
---

# 🔍 Slabé signály týdne 48/2026

*Vygenerováno: 23. 11. 2026 | Zdrojů prohledáno: 48 | Agent: Weak Signals v1*

---

## 🧩 Meta-vzorec tohoto týdne

> Tento týden se opakuje motiv 'skrytých vedlejších kanálů' — ať už jde o metadata kamery, která prozrazují zvuk, architektonické vrstvy neuronových sítí, které spolupracují neočekávaným způsobem, nebo post-kvantové hrozby pro komunikaci, kterou považujeme za zabezpečenou. Systémy, které považujeme za pochopené, obsahují emergentní chování, jež se projeví až při změně kontextu.

---

## 5 signálů týdne

### 🔭 Signál 1: Skrytá akustická špionáž přes metadata kamery

**Disciplíny:** kybernetická bezpečnost · mobilní senzorové systémy

**Proč to zatím nikdo nesleduje:**  
Android 12+ zavedl ochranu proti odposlouchávání přes gyroskop, takže se téma zdá vyřešené. Nikdo nepředpokládal, že Camera2 API poskytuje jiný boční kanál.

**Mechanismus:**  
Metadata kamery obsahují informace o optické stabilizaci, které reagují na vibrace způsobené zvukem. Útočník nepotřebuje oprávnění k mikrofonu — stačí přístup ke kameře, který má většina aplikací. To znamená, že současné bezpečnostní modely mobilních OS mají systematickou slepou skvrnu.

**Horizont:**  
Během 2–4 let se očekává masivní rozšíření AR/VR brýlí a chytrých kamer, které budou permanentně aktivní. Pokud se tento vektor nezacelí, stanou se tyto zařízení ideálními odposlouchávacími nástroji.

**Zdrojové práce:**
- _Your Camera Can Hear You: Side-Channel Acoustic Eavesdropping via Android Camera2 Metadata_

**❓ Wildcard pro podcast:**
> Co když je vaše příští chytrá televize s kamerou dokonalým odposlechem, i když má mikrofon vypnutý?

---

### 🧬 Signál 2: Kvantové počítače ohrožují i metadata hlasové komunikace

**Disciplíny:** post-kvantová kryptografie · anonymní komunikační protokoly

**Proč to zatím nikdo nesleduje:**  
Diskuse o post-kvantové kryptografii se soustředí na šifrování obsahu. Ochrana metadat — kdo s kým a kdy komunikuje — zůstává na okraji, přestože metadata jsou často cennější než obsah.

**Mechanismus:**  
Práce ukazuje funkční hlasovou komunikaci přes Tor s post-kvantovou výměnou klíčů. Kritické je, že chrání i časování a síťové identity. Pokud kvantové počítače prolomí současnou asymetrickou kryptografii, všechna dnes zaznamenaná metadata budou zpětně dešifrovatelná — a metadata nelze dodatečně 'přešifrovat'.

**Horizont:**  
Za 5–10 let, až budou kvantové počítače schopné útoku typu 'harvest now, decrypt later'. Státní aktéři již dnes sbírají šifrovanou komunikaci pro budoucí dešifrování.

**Zdrojové práce:**
- _Metadata-Private Voice Communication over Tor using Post-Quantum Key Encapsulation_

**❓ Wildcard pro podcast:**
> Jsou vaše dnešní telefonní hovory s právníkem nebo lékařem bezpečné, když je někdo dešifruje za deset let?

---

### ⚡ Signál 3: Transformery se učí vlastní architekturu za běhu

**Disciplíny:** strojové učení · adaptivní výpočetní systémy

**Proč to zatím nikdo nesleduje:**  
Výzkum AI se soustředí na škálování parametrů a tréninkových dat, architektura je považována za fixní hyperparametr. Myšlenka, že model mění svou strukturu během trénování, je radikálně jiná.

**Mechanismus:**  
Model Carving umožňuje transformeru optimalizovat vlastní topologii — které vrstvy a v jakém pořadí použít. To naznačuje přechod od 'model jako statická struktura' k 'model jako dynamický organismus'. Důsledky pro interpretovatelnost, bezpečnost a energetickou eficienci jsou neprozkoumané.

**Horizont:**  
Za 3–6 let, pokud se přístup ukáže škálovatelný. Kritická otázka: jak auditovat systém, který mění svou vlastní strukturu?

**Zdrojové práce:**
- _Model Carving: Training Transformers That Optimize Their Own Topology_
- _Functional Depth Is Learned: Isolating the Computation That Layers Produce Only Together_

**❓ Wildcard pro podcast:**
> Jak regulujete AI, která se sama přestavuje způsobem, kterému ani její tvůrci nerozumí?

---

### 🌀 Signál 4: Malé modulární reaktory pro lodě mění geopolitiku moří

**Disciplíny:** jaderná energetika · námořní logistika

**Proč to zatím nikdo nesleduje:**  
Diskuse o SMR se soustředí na pozemní elektrárny. Námořní aplikace jsou vnímány jako vzdálená budoucnost, přestože jaderné ponorky a ledoborce existují desítky let.

**Mechanismus:**  
Plně elektrické lodě s SMR a bateriovým úložištěm radikálně mění operační dosah — žádné tankování, minimální logistická stopa. Pro vojenské námořnictvo to znamená nezávislost na ropných přístavech; pro nákladní dopravu potenciálně nulové emise. Práce řeší klíčový problém: jak reaktor reaguje na náhlé změny zátěže.

**Horizont:**  
Za 7–12 let pro první komerční nasazení. Klíčová překážka není technická, ale regulatorní a pojistná.

**Zdrojové práce:**
- _Load-Following Dynamics of an SMR-Powered All-Electric Ship with Battery Energy Storage_

**❓ Wildcard pro podcast:**
> Kdo bude kontrolovat moře, když flotily nebudou potřebovat ropné základny?

---

### 🔮 Signál 5: Explicational statistics jako nová kategorie vědění v éře AI

**Disciplíny:** statistika · filozofie vědy · AI governance

**Proč to zatím nikdo nesleduje:**  
Debata o AI se soustředí na predikční výkon a bezpečnost. Otázka 'jaký druh vědění je vlastně cenný, když AI predikuje lépe než člověk' zůstává akademicky marginální.

**Mechanismus:**  
Autor rozlišuje 'explicational statistics' — statistické znalosti, které vysvětlují mechanismy — od pouhé predikce. Tvrdí, že právě tento typ znalostí nabývá na hodnotě, protože AI automatizuje predikci, ale ne porozumění. To má důsledky pro vzdělávání statistiků, design AI systémů i regulaci.

**Horizont:**  
Za 3–5 let, až se ukáže, že čistě prediktivní AI systémy selhávají při změnách kontextu (distribution shift). Poptávka po 'vysvětlujícím' typu expertise poroste.

**Zdrojové práce:**
- _Explicational statistics: research for an AI age_

**❓ Wildcard pro podcast:**
> Stane se 'rozumět proč' luxusní dovedností pro elity, zatímco běžní lidé budou jen konzumovat predikce?

---

## 📚 Prohledané zdroje tento týden

- **arXiv**: 40 položek
- **fiia.fi**: 4 položek
- **evonomics.com**: 4 položek

---

*Tento report je surový materiál pro podcast. Interpretace a narativ jsou na tobě.*

*Agent prohledal: arXiv, bioRxiv, medRxiv, SSRN a 10 think-tank RSS feedů.*