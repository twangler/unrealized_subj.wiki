unrealized_sb konzept:

Basis: 

	~200 Trainingssätze, bestehend aus verschiedenen Phänomenen 
	(VVINF, VVPP, CJ)

Embedding für subjektlose Verben:

	[semantische Verbklasse, syntaktischer Tag, Morphologie, N-best 	Nominalisierungen, N-best Paraphrasen, Wortkontext (CJ?)] 

Candidates:

	Nomen innerhalb des Satzes (Erweiterung: Kontext -2 Sätze).

	Embedding für Candidates:

		[Morphologie, Supersense, Distanz zu V, N-best Paraphrasen, Pronomen]



Distant Supervision: Sampling von Trainingsdaten über dewag-Lookup. Vorgehen: Hadoop, geparster dewag, dynamische Erstellung von Embeddings.

Ziel: Modellvorhersage auf ungetaggten Daten, welcher Kandidat das wahrscheinlichste Subjekt für eine gegebene Verbphrase ist.

Fragen: Überwachtes Lernen oder semi-überwachtes Lernen? ML-Algorithmus (perceptron, svm,  ?