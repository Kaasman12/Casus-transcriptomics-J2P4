
# NOD-like receptors zijn betrokken bij reumatoïde artritis


## 📁 Inhoud/structuur

- `Ruwe data` –Dit is de map met alle Ruwe data behalve het menselijk genoom (die staat in bronnen)
- `Verwerkte data` - Hierin staat alle verwerkte data
- `Code` – Hier staat de code geschreven in R
- `Bronnen` - deze map is voor de gebruikte bronnen 
- `Figuren` - Alle gemaakte figuren staan hierin
- `Databeheer` - hierin staat hoe de github pagina in elkaar zit en waarom
---

## Introductie

Reumatoide artritis, ook bekend als reuma, is een auto-imuunziekte. Reuma patiënten hebben last van ontstekingen in de gewrichten waardoor bewegen lastiger word en pijn doet. Op dit moment is er nog geen behandeling om reuma volledig te genezen, maar het kan wel geremd worden om de beweegbaarheid van gewrichten beter te behouden. [(UMC Utrecht, n.d.)](https://www.umcutrecht.nl/nl/ziekte/reumatoide-artritis) In 2024 waren er in nederland bij schatting van het RIVM 282.800 mensen met reuma. De kans op reumatoïde artritis is hoger bij ouderen, ook komt het vaker voor bij vrouwen dan bij mannen.[(RIVM, n.d.)]( https://www.vzinfo.nl/reumatoide-artritis-ra/leeftijd-en-geslacht)

Om er achter te komen of iemand reuma heeft kan je kijken naar ACPA (Anti-Citrullinated Protein Antibodies). ACPA zijn antistoffen tegen het eiwit CCP die in het bloed gevonden kunnen worden bij mensen met reumatoïde artritis. Wanneer iemand een positieve ACPA-test heeft in combinatie met gewrichtsontstekingen, is de kans groot dat die persoon reuma heeft. [(Kurowska et al., 2017)](https://pmc.ncbi.nlm.nih.gov/articles/PMC5820977/),[(Reuma Magazine, 2022)](https://reumamagazine.nl/reuma-van-a-z/acpa/) 

Genetische informatie kan mogelijk ook gebruikt worden om reuma te ontdekken. Door te kijken naar de verschillen in genexpressie kan reuma mogelijk eerder gevonden worden of kan er een betere behandeling voor worden bedacht. Er is al wat onderzoek uitgevoerd met dit idee, er is bijvoorbeeld gevonden dat veel genen die te maken hebben met actine filamenten andere expressie tonen bij vroege reuma. [Platzer et al. (2019)]( https://pmc.ncbi.nlm.nih.gov/articles/PMC6657850/#sec001)

In dit onderzoek wordt de sequencing data van reuma patiënten vergeleken met data van gezonde mensen om te ontdekken welke genen andere expressie tonen, ook wordt er gekeken naar de genetische pathways die betrokken zijn bij reuma en wat er anders aan is dan normaal.
Voor dit onderzoek zijn de volgende deelvragen opgesteld.
- 	Welke genen komen anders tot expressie in het gewrichtsslijmvlies van patiënten met reuma ten opzichte van gezonde mensen?
- 	Welke genetische pathways zijn betrokken bij reuma?


## Methoden
Voor dit onderzoek zijn RNA-sequencinggegevens gebruikt van vier patiënten met reuma en vier controlepatiënten zonder reuma. De monsters zijn verkregen uit gewrichtsslijmvlies door middel van een synoviumbiopt. De patiënten met reuma waren meer dan één jaar vóór afname van het biopt positief getest op ACPA. De gebruikte dataset is afkomstig uit [Platzer et al. (2019)]( https://pmc.ncbi.nlm.nih.gov/articles/PMC6657850/#sec001) en de sequencing is uitgevoerd met een Illumina-sequencer.

De transcriptomicsanalyse is uitgevoerd in R. Het menselijke referentiegenoom [(zie hier)](https://www.ncbi.nlm.nih.gov/datasets/genome/GCF_000001405.40/) is geïndexeerd met de package Rsubread (versie 2.24.0; [Liao et al. (2019)](https://www.bioconductor.org/packages//release/bioc/html/Rsubread.html)). Vervolgens zijn alle monsters gemapt tegen het referentiegenoom, waarbij per monster een BAM-bestand is gegenereerd [.BAM_bestanden](Verwerkte_data/.BAM_bestanden). Het aantal reads per gen is bepaald en samengevoegd in een countmatrix. Differentiale genexpressie is geanalyseerd met DESeq2 (versie 1.50.2; [Love et al. (2014)](https://link.springer.com/article/10.1186/s13059-014-0550-8)). Genen met een aangepaste p-waarde < 0,05 zijn als significant beschouwd.

De significante genen zijn gebruikt voor een Gene Ontology (GO)-analyse [(Ashburner et al., 2000)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3037419/) om biologische processen te identificeren die verschillen tussen beide groepen. Deze analyse is uitgevoerd met "enrichGO()" uit het clusterProfiler package van Bioconductor. (versie: 3.23, [Yu et al., (2012)](https://pmc.ncbi.nlm.nih.gov/articles/PMC3339379/)) Daarnaast is met KEGG (Kyoto Encyclopedia of Genes and Genomes)[(Kanehisa & Goto, 2000)](https://academic.oup.com/nar/article/28/1/27/2384332) onderzocht welke pathways verrijkt waren. KEGG is een database van biologische processen en pathways om te gebruiken voor onderzoek.[(KEGG: Kyoto Encyclopedia of Genes and Genomes, n.d.)](https://www.genome.jp/kegg/) Het volledige R-script met de gebruikte analyse is opgenomen in het mapje [Code](Code), zodat de analyse reproduceerbaar is en de methode is ook te zien in (figuur 1).

<p align="center">
  <img src="figuren/Flowschema.png" alt="Flow" width="600"/>
  
  <em>Figuur 1: Flowchart van de uitgevoerde methode voor de transcriptomics analyse van synovium monsters van reuma patiënten</em>
</p>

## 📊 Resultaten
DESeq analyse:
Er is een deseq analyse uitgevoerd op de sequencing data van de synovium monsters, hieruit is een volcanoplot gekomen. 
Enkele genen, zoals ANKRD30BL, MT-ND6 en SRGN, vallen sterk op in de [volcanoplot (figuur 2)](figuren/VolcanoplotWC.png), omdat deze een groot verschil laten zien tussen de groepen en ook erg significant zijn. Dit kan betekenen dat deze genen mogelijk betrokken zijn bij processen die een rol spelen bij reumatoïde artritis.

<p align="center">
  <img src="figuren/VolcanoplotWC.png" width="400"/>
</p>

<sub>Figuur 2: In deze volcanoplot staan de genen die verschillen tussen de onderzochte groepen. Op de horizontale as staat de log2 fold change en op de verticale as staat hoe significant het verschil is. De rode punten geven genen aan die zowel een groot verschil in expressie als een significante p-waarde hebben. De groene punten laten genen zien met een verschil in expressie, maar met minder sterke statistische ondersteuning. De punten in het midden hebben geen significant verschil.

GO analyse:
Er is een gene ontology (GO) analyse om te identificeren welke processen verschillen met elkaar. Uit de GO analyse vallen vooral de MAPK signaling pathway, Epstein-Barr virus infection en NOD like receptor signaling pathway op. Deze drie staan het hoogst in de [dotplot (figuur 3)](figuren/dotplotGO.png) wat betekend dat ze de hoogst gene ratio’s hebben. De MAPK signaling pathway heeft de hoogste gene ratio maar is minder significant dan de NOD like receptor signaling pathway. (figuur 3)

<p align="center">
  <img src="figuren/dotplotGO.png" width="400"/>
</p>

<sub>Figuur 3: Dotplot uit de GO analyse, De grootte van de punten geeft aan hoeveel genen betrokken zijn bij een pathway, terwijl de kleur de significantie van het resultaat weergeeft.

Pathway analyse:
er zijn pathways geanalyseerd met de KEGG database om erachter te komen welke pathways actief zijn bij reuma. Uit de pathway analyse van de NOD like receptor signaling pathway [(hsa04621)]( figuren/hsa04621.pathview.png) met de KEGG database is gekomen dat de pro-inflammatory effects bij patiënten met reuma hoger zijn dan normaal. (figuur 4) Ook wordt er een hogere expressie in pro-inflammatory cytokines waargenomen. Deze twee verschillen hebben allebei iets te maken met ontstekingsreacties die ook veel voorkomen bij reuma.

<p align="center">
  <img src="figuren/hsa04621.pathview.png" width="600"/>
</p>

<sub>Figuur 4: Pathway van de NOD-like receptors uit de pathway analyse met KEGG (hsa04621), rood is up-regulated en groen is down-regulated.


## Conclusie
In dit onderzoek werd onderzocht welke genen en genetische pathways zijn betrokken bij reumatoïde artritis. Op basis van de uitgevoerde transcriptomics en pathwayanalyses kan worden geconcludeerd dat de genexpressie in het gewrichtsslijmvlies van patiënten met reumatoïde artritis verschilt van die van gezonde controles.

Uit de differentiële genexpressieanalyse bleek dat onder andere ANKRD30BL, MT-ND6 en SRGN significant anders tot expressie komen bij patiënten met reuma. Deze genen kunnen daarom betrokken zijn bij de ziekte of de ontstekingsprocessen die daarbij optreden. Daarnaast liet de GO-analyse zien dat vooral de MAPK signaling pathway, NOD-like receptor signaling pathway en Epstein–Barr virus infection pathway verrijkt zijn. De KEGG-pathwayanalyse van de NOD-like receptor signaling pathway toonde bovendien een verhoogde expressie van genen die betrokken zijn bij pro-inflammatoire effecten en de productie van pro-inflammatoire cytokinen. Dit kan betekenen dat NOD-like receptors een belangrijke rol spelen bij de ontstekingen van reuma.

Hoewel dit onderzoek aanwijzingen geeft voor genen en pathways die betrokken zijn bij reumatoïde artritis, zijn de resultaten gebaseerd op een kleine onderzoeksgroep van vier patiënten en vier gezonde controles. Hierdoor moeten de resultaten voorzichtig worden geïnterpreteerd. Vervolgonderzoek met een grotere steekproef is nodig om de gevonden verschillen te bevestigen en de rol van deze genen en pathways verder te onderzoeken.

