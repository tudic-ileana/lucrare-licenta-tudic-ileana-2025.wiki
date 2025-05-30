# Analiza satisfactiei clientilor bancari - Data Mining

Acest proiect de licenta, apartinand studentei _**TUDIC ILEANA**_, exploreaza perceptiile si nivelul de satisfactie al clientilor bancari prin analiza raspunsurilor colectate printr-un chestionar online. Procesul a inclus prelucrarea datelor, analiza descriptiva, generarea de tabele pivot si aplicarea de algoritmi de machine learning pentru clasificare si segmentare.

***

## 📋 Descrierea datelor si a chestionarului

Datele au fost colectate printr-un chestionar distribuit online, completat de 97 de respondenti din diferite localitati din Romania. Chestionarul a inclus variabile demografice (sex, varsta, localitate, utilizarea aplicatiei mobile) si itemi de satisfactie pe 6 dimensiuni:
	•	interactiunea cu personalul bancii
	•	claritatea comisioanelor
	•	rapiditatea solutionarii cererilor
	•	aplicatia mobila
	•	platforma online
	•	satisfactia generala

Toate raspunsurile au fost exprimate pe o scala Likert de la 1 (foarte slab) la 5 (foarte bun). 

Formularul de colectare a datelor poate fi accesat aici: https://forms.gle/VaYuBEnuxBEecw2G6

Tabelul cu datele corespunzătoare formularului, întainte de preprocesare: https://docs.google.com/spreadsheets/d/1aTreC0qrJRyEqsVuHqzGQQgSLkifnifh_EhWSTjebiE/edit?usp=sharing

Varianta preprocesata a datasetului, folosita in analize poate fi gasit in: _**raspunsuri_participanti.csv**_

***

## ⚙️ Prelucrarea si analiza datelor

Datele au fost incarcate si procesate in Python, cu ajutorul bibliotecilor pandas, matplotlib, seaborn si scikit-learn.

Preprocesarea a inclus:
	•	eliminarea duplicatelor
	•	conversia variabilelor categorice
	•	normalizarea valorilor numerice
	•	regruparea varstelor si localitatilor

***

## 📊 Analiza descriptiva

In cadrul analizei descriptive s-au generat:
	•	distributii ale scorurilor pe fiecare dimensiune
	•	scoruri medii in functie de varsta, sex, utilizarea aplicatiei si localitate
	•	heatmap cu corelatii intre dimensiuni

Graficele sunt disponibile in folderul figuri/.

*** 

## 📈 Modele de analiza

S-au aplicat urmatoarele metode:
	•	K-means clustering pentru identificarea grupurilor de clienti cu profiluri similare de satisfactie
	•	Arbore decizional pentru a estima importanta fiecarei dimensiuni si a variabilelor demografice in prezicerea satisfactiei generale

***

## 🗂 Structura codului
	•	data_loader.py – incarca si curata datele
	•	descriptiva.py – genereaza graficele descriptive
	•	genereaza_tabele_pivot.py – construieste tabelele pivot
	•	interpretare.py – contine analiza pe corelatii si importanta variabilelor
	•	main.py – punct de intrare pentru rularea intregului flux de analiza