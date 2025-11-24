# Vyhodnocení experimentů PSO

[GitHub](https://github.com/WinterKRALLe/Geneticky-algoritmus-binarni-problem)

Parametry experimentu: Dimenze = 30, Populace = 30, MaxFES = 10 000, 10 běhů.

### 1. Celkové shrnutí výsledků

| Funkce | Nejlepší varianta (průměr) | Poznámka |
| :--- | :--- | :--- |
| Sphere | Varianta 2 (Star, const w) | Excelentní přesnost (řádově $10^{-4}$). |
| Rosenbrock | Varianta 3 (Ring, const w) | Nejlepší výsledek, i když daleko od optima (problém údolí). |
| Rastrigin | Všechny selhaly | Všechny varianty uvízly v lokálních optimách (hodnoty okolo 50-60). |
| Ackley | Varianta 3 (Ring, const w) | Nejstabilnější výsledky a nejnižší průměrná chyba. |

---

#### Sphere (Unimodální, jednoduchá)
Vítěz: Varianta 2 (Průměr: $6.37 \cdot 10^{-4}$)  
Zde se nejlépe projevila globální topologie (Star) v kombinaci s konstantní setrvačností. Tato varianta umožňuje nejrychlejší konvergenci, protože všechny částice jsou "taženy" k nejlepšímu nalezenému řešení.  
Varianta 1 (Lineární setrvačnost) zde paradoxně dosáhla horších výsledků ($10^{-1}$) než Varianta 2. To naznačuje, že pro tuto funkci a tento počet evaluací bylo agresivnější nastavení konstantního $w=0.7$ výhodnější než postupné snižování.

<p align="center">
  <img alt="" src="./convergence_sphere.png">
</p>

#### Rosenbrock (Unimodální, ale obtížná - "banánové údolí")
Vítěz: Varianta 3 (Průměr: 63.78)  
Díky pomalejšímu šíření informací v populaci (částice vidí jen sousedy) se roj tak rychle neshlukl do jednoho bodu a dokázal lépe prohledávat dno údolí.  
Varianta 1 (Star) měla průměrnou chybu téměř dvojnásobnou (108.5) oproti Variantě 3.

<p align="center">
  <img alt="" src="./convergence_rosenbrock.png">
</p>

#### Rastrigin (Silně multimodální)
Výsledek: Remíza (špatné výsledky u všech)  
Hodnoty okolo 50-60 indikují, že algoritmus uvízl v lokálních optimách velmi daleko od globálního optima (0).  
Dimenze 30 je pro populaci 30 částic a pouhých 10 000 evaluací u Rastriginovy funkce velmi náročná. Algoritmus nemá dostatek "času" (FES) ani diverzity na to, aby unikl z mnoha lokálních pastí. Zde by pomohla výrazně větší populace nebo restartovací strategie, případně vyšší MaxFES.

<p align="center">
  <img alt="" src="./convergence_rastrigin.png">
</p>

#### Ackley (Multimodální, "trychtýř" s mnoha jamkami)
Vítěz: Varianta 3 (Průměr: 0.24)
Varianta 2 (Star) byla velmi nestabilní (Std: 0.91). Měla sice jeden "šťastný" běh (0.001), ale průměrně končila špatně (1.56). Globální topologie způsobila předčasnou konvergenci do lokálního minima.  
Varianta 3 (Ring) byla konzistentní. Udržela diverzitu populace déle, což jí umožnilo lépe "propadnout" do oblasti globálního minima.

<p align="center">
  <img alt="" src="./convergence_ackley.png">
</p>