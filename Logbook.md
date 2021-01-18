# Summary of group meeting on 18/1 - 2020
**Time:** kl.18 - 12

**Present:** Alle   

**Summary:**       
**Eksamen**    
* Rapporten fik ikke nogen karakter.   
* Scrum var skrevet meget kort beskrevet(to weak) - det skulle være bedre beskrevet.
* Figurerne havde for mange fejl - skulle have rettet dem igennem for fejl (kigge bedre på efter figurerne efter implementeringen).
* Teksten beskriver for meget figurene/diagrammer - ikke reelle handlinger/tanker bag, hvilket teksten burde.
***

# Summary of group meeting on 17/1 - 2020
**Time:** kl.14 - 15

**Present:** Alle   

**Summary:**    
Gruppen mødtes for at øve fremlæggelse.   
**Mødes i morgen kl.8**
***

# Summary of group meeting on 16/1 - 2020
**Time:** kl.10 - 15:30

**Present:** Alle   

**Summary:**    
Gruppen mødtes til at arbejde med rettelser af rapporten og fremlæggelsen til den mundtlige eksamen d.18/01.   
**Aftalte at mødes kl. 14 d.17/01 for at gennemgå den endelige fremlæggelse**
***

# Summary of group meeting on 18/12 - 2020
**Time:** kl.12:30 - kl.15:15    

**Present:** Alle   

**Summary:**    
Gruppen mødtes til review af processen og samarbejdet

**Aftalte møde d.16/1 kl. 10 for at lave fremlæggelsesvideo**

***

# Summary of group meeting on 13/12 - 2020
**Time:** kl.8 - kl.2   
Pause mellem kl.17:30 - kl.19:30.  

**Present:** Alle   

**Summary:**    
Gruppen afholdte stand-up kl.8:05.    
Gruppen fortsatte med at læse rapporten igennem. 

**Aftalte møde d.18/12 kl.12:30 for at evaluere processen.**

***

# Summary of group meeting on 12/12 - 2020
**Time:** kl.8 - kl.22.  
Pause mellem kl.17:15 - 20:00.   

**Present:** Alle   

**Summary:**    
Gruppen afholdte stand-up kl.8:05.    
ISA88 blev fjernet, da det ikke er et obligatorisk krav at have med i rapporten.   
Gruppen, uden Anders, læste rapporten igennem for at færdiggøre.
***

# Summary of group meeting on 11/12 - 2020
**Time:** kl.8 - kl.16:10
Anders (kl.8:04) og Nichlas (kl.8:11) mødte lidt senere.    

**Present:** Alle   

**Summary:**   
Vejledermøde kl.13 
Gruppen afholdte stand-up kl.8:15.   
Gruppen læste rapporten igennem for at rette og tilføje.

Vejledermøde:
- optimization with respect to time.
- before table of contents does not count.
- references / Bib it COUNTS.
- The plan for now: presentation will be live (including the Presentation of the video).
***

# Summary of group meeting on 10/12 - 2020
**Time:** kl.8 - kl.16:10

**Present:** Alle   

**Summary:**   
Afholdt stand-up kl. 8:10 og igen kl. 14:10.   
Mødet med vejleder blev rullet til kl.13 d. 11/12.   

Gruppen har placeret "Brewing machine" som sekundær aktør, fordi vi ikke direkte snakker til SCADA' en - i Use Case diagrammet.   
Gruppen har implementeret en kombination mellem MES/SCADA og derved ikke et HMI.    
HMI defineres af gruppen, som et visuelt interfaces der er placeret "direkte" på maskinen.  
Gruppen læste rapporten igennem hver for sig, og samlede op på kommentarer efterfølgende.   
***

# Summary of group meeting on 9/12 - 2020
**Time:** kl.8 - kl.16

**Present:** Alle   

**Summary:**   
Startede med ICPS fremlæggelse kl.8:15 - 8:30.    
Afholdt Stand-up kl.8:35 og fortsatte derefter med at skrive på rapporten.   
***

# Summary of group meeting on 8/12 - 2020
**Time:** kl.8 - kl.16:20

**Present:** Alle   

**Summary:**   
Der blev afholdt daily stand-up: kl.8 og kl. 14.  
Snakkede om optimeringen.  
Ift. "class diagram" - viser (den primære) relationen mellem f.eks. machine og brewMes, sker via variablen machines.  
Gennemgik ICPS fremlæggelse d. 9/12
***

# Summary of group meeting on 7/12 - 2020
**Time:** kl. 12 

**Present:** Alle   

**Summary:**
Gruppen så pressemødet kl.12 først og påbegyndte arbejdet efterfølgende.
   
Hvad skal testen og hvordan?   
- Kører simulationen: også igennem docker (for at kunne køre programmet på flere maskiner)
- Systemet kan kører med maskinen
- Kører en batch (og lave en batch rapport)

Hvem skal tage over på SDU og teste? Laust og Kas   

Containerize systemet.

Der blev afholdt scrum stand-up.

**Agenda for next group meeting:** 
* Stand-up kl.8 
* Arbejde ude på SDU (Laust og Kas) kl.11-13

EFTER NYTÅR:
Laves en video til præsentationen.

***

# Summary of group meeting on 5/12 - 2020
**Time:** kl.12 - kl.14:20

**Present:** Alle   

**Summary:**   
Arbejde med ICPS fremlæggelse til d. 9/12.   
På onsdag køres hele præsentation på en computer: Laust    
Fortæller om:    
Part A - Kas, Teis og Anders.  
Part B - Lise, Nichlas og Laust.   

**Next group meeting:** Mandag d. 7/12 kl. 10:30.  

***

# Summary of group meeting on 4/12 - 2020
**Time:** kl.8:30 - kl.

**Present:** Alle   

**Summary:**    
plan for i dag:
- Merger det sidste ind i develop branchen
- Merger fra develop til master branchen
- Implementer maintenance bar.
- Kigge på OEE. 
- Fjerne linjer, hvis de ikke benyttes
- Skal der tilføjes mere til koden?
- Rapport

Produktet(koden) overholder kravene.    
Dog, søger vi på batch id i stedet for at søge på timestamp, hvilket er en bedre løsning. 
- ISA88 mangler at bleve skrevet
- Optimeringen (ift. the optimal speed) skal vi lige spørge vores vejleder omkring.

Hvis vi vil tilføje mere:    
- Plan the production of batches.
- Containerization kunne være guld til rapporten (using docker) (snakke om microservices).
- En maintanance bar.    

Møde med Parisa fra kl.9 - 9:45   
Values for OEE calculation:   
- machine speed: 200 (The machine is running at max speed)
- to produce: 100
- defect products: 3

Video at the exam: Vejleder ønsker stadig en video til eksamen (maskinen vil ikke være i eksamenslokalet).   

Sidste sprint (sprint 3) - Daily scrum (måske endda to gange daglig):    
- Test med maskinen på SDU
- Error function
- Docker image for microservices
- Pakke diagram

**Agenda for next group meeting:** 
* Hvordan vil vi præsenterer på onsdag?
* Øve fremlæggelse
* Snakke om mulige spørgsmål

***

# Summary of group meeting on 30/11 - 2020
**Time:** kl.13 - kl.17

**Present:** Alle   

**Summary:**   
Arbejdede på ICPS - TA2 til d. 9/12 - og blev færdige.

***

# Summary of group meeting on 27/11 - 2020
**Time:** kl.8:30 - kl.16

**Present:** Alle   

**Summary:**   
Kiggede på feedback fra ICPS første TA.   

Aftalt, hvornår vi arbejde på ICPS TA 2: Mandag d. 30/11 kl.13

Arbejdsplan for i dag:   
* Færdiggøre sprint
* Review af sprint
* Afslutte det i gangværende arbejde
* Finde ud af, hvad vi gerne vil have feddback på, angående reporten
* Arbejde på report draft 
* Næste sprint

I rapporten:
* Design og implementering (Vigtigt: API, hjemmeside og meget lidt backend)
* Architecture

Anders afleverer draft og sender den til de andre grupper.

**Møde med vejleder (kl.9 - 9:15)**:
* Skal kun være tilknyttet til simulatoren på computeren, ikke maskinen.
* Spurgte om at få ekstra tid til projektet (en ekstra uge/skubbe den til fredag).
* Eksamen: Gruppepræsentation - demo (kan være en video eller præsentere live til eksamen). Vejleder anbefaler at lave en demo video og præsenterer den live. 
* Eksamen: Eksamensdagen kommer indenfor den næste uge (uge 49).
* Eksamen Vejleder spørg Eun-Young om det er fysisk eller digitalt fremmøde?

***

# Summary of group meeting on 20/11 - 2020
**Time:** kl.8:30 - kl.16

**Present:** Alle   

**Summary:**   
Møde med Parisa fra kl.9-9:25.   
* Draft: Er til for at sikre, at vi er på rette vej.   
-> Lav et resume af det, som vi allerede har.       
-> Færdiggør så meget som muligt.    

Dannede overblik over manglende issues og arbejdede videre med koden(lukkede nogle issues).   
Vi fokuserede på at få færdiggjort koden før, vi begyndte på at skrive på rapporten.   

Display live data: benytter web sockets stedet for long polling.   

***

# Summary of group meeting on 19/11 - 2020
**Time:** kl.12 - kl.14

**Present:** Alle

**Summary:**  
Arbejde med simulatoren for at teste programmet (https://docs.google.com/document/d/1pMkVQSx8wMCtdRlP04csOPicpdx56tbPPJs5_jWEu7I/edit).   
    
Snakkede om:     
* SKAL ikke lave et dashboard, derfor kan det godt vente, da vi kan lave en PDF (Evt. til 3 sprint).
* Implementer kun dashboard, HVIS vi har mere tid, ellers er det ikke nødvendigt.
* Batch skal prioriteres - Vi skal kunne skrive til batch.  
  

**Agenda for next group meeting:** 
* Figure out how far along we are.
* Discuss if we have the time for implementing both PDF and dashboard batch report.
* Where our focus should be this week.
* What do we want feedback on and what do we need to write for the draft.

***

# Summary of group meeting on 13/11 - 2020
**Time:** kl.8:30 - kl.16

**Present:** Alle   
Teis kom forsent (mødte 5 min. efter).   

**Summary:**   
Kiggede på pull requests.   
Vejlermøde med Parisa kl.9.    

For error function.  
Input: speed, products, beertype.  
Output: totalproducts (-defectProduct).     

Vejledermøde med Parisa kl.9 på næste fredag d. 20/11.   
Fik lavet et presentations mock-up til at næste vejledermøde.   

Bookede simulateren torsdag d. 19/11 fra kl. 12-14.  

Arbejdede videre på projektet.   

***

# Summary of group meeting on 11/11 - 2020
**Time:** kl.13:15 - kl.14

**Present:**  Alle 

**Summary:**   
Lavede evaulering af semesteret.   
Anders tager til mødet på fredag kl.10-10:10.   

***

# Summary of group meeting on 9/11 - 2020
**Time:** kl.12 - kl.15

**Present:** Alle (undtagen Anders)

**Summary:**   
Kiggede på hipernate og arbejde videre på projektet.

***

# Summary of group meeting on 6/11 - 2020
**Time:** kl.8:30 - kl.16

**Present:** Alle 

**Summary:**  
Placering af: 
* Front end (Webside) - gemmes i en under mappe til nuværende projekt, i samme repo.
* Back end (database) - en SQL fil laves og gemmes i en mappe for sig selv i samme repo.
***

# Summary of group meeting on 2/11 - 2020
**Time:** kl.13 - kl.15:30

**Present:** Alle

**Summary:**   
Arbejdede på ICPS - part B.
Blev færdig med ICPS og afleverede den færdig opgave med part A og B.
***

# Summary of group meeting on 30/10 - 2020
**Time:** kl.8:30 - kl.16

**Present:** Alle

**Summary:**   
Planlage sprint 2 ud fra produktbackloggen.   
Opdeler issus i alle tre lag - præsentation, domæne og persistens (Et sprint indeholder alle tre lag.).    
Aftalte at pairprogramme og skifte partner efter behov. 
Første opdeling er følgende:
* Anders og Laust
* Kas og Teis
* Lise og Nichlas

**Agenda:** 
* Horizontal vs vertical
* Møde med parisa (ikke meget at sige, bare en status)
* Diskuter issues.
* Planlæg sprintbacklog
* Snak om arbejdsfordeling (pair programming eller andet) (Skal man bare tage arbejdsopgaver efter forgodtbefindende, eller skal der være et system)
code  

**Agenda for next group meeting:** 
* Aftalt møde mandag d.2/11 kl. 13 for at få lavet ICPS - part B. 
* Aftalte mød med Parisa d.6/11 kl.10.  

***

# Summary of group meeting on 28/10 - 2020
**Time:** kl.16:15 - kl.17:45

**Present:** Alle 

**Summary:**   
Backlog planlægning.   
Mødtes for at sætte 'product backloggen' op.  
MachineVariable blev fjernet, fordi gruppen benytter Gson (@expose)(MachineVariable blev lavet for at kunne vise data i præsentationslag.)   

**Agenda for next group meeting:** 
* Sprint planlægning 
* Afstemning angående om sprint indeholder alle tre lag eller "et lag" afgangen. 

***

# Summary of group meeting on 23/10 - 2020
**Time:** kl.8:30 - kl.11:45

**Present:** Ander, Kas, Laust, Lise og Nichlas.   
Teis var til møde hele dagen.   

**Summary:**     
Fortsatte arbejdet med rapporten (analyse og design).
Det første sprint blev færdig.

Der blev afholdt et sprint review:
* Gruppen har fået færdiggjort analyse og design - dog er der stadig nogle enkelte opgaver, som er blevet placeret i icebox, fordi gruppen manglede nået viden for at kunne forklarer problemerne. 

Nichlas og Kas fortalt om Spring.     

***

# Summary of group meeting on 22/10 - 2020
**Time:** kl.8:30 - kl.16  
Teis gik kl. 15  
Anders gik kl.15:40  

**Present:** Alle

**Summary:**   
Arbejdede videre på:   
* Design klasse diagram
* Rapporten (Analyse og design)

Blev færdig med:
* Design klasse diagram

***

# Summary of group meeting on 21/10 - 2020
**Time:** kl.8:30 - kl.16

**Present:** Alle (Teis mødte kl.8:40)   
Teis var til møde fra kl.12:30 - 14.   

**Summary:**   
Arbejdede videre på:   
* Systemfunktionskontrakterne
* Analyseklassediagram
* White box sekvensdiagram
* Rapporten (Analyse og design)

Afholdte vejledermøde med Parisa kl. 10 - 10:40.   
Aftalte næste vejledermøde: Fredag d.30/10 kl.9.   

Begyndte at arbejde på:  
* EER diagram
* Tabel diagram
* Design klasse diagram

Blev færdig med:
* Systemfunktionskontrakterne
* Analyseklassediagram
* Black box sekvensdiagram
* White box sekvensdiagram
* EER diagram
* Tabel diagram

***

# Summary of group meeting on 20/10 - 2020
**Time:** kl.8:30 - kl.16

**Present:** Alle

**Summary:**    
Arbejdede på:
* Domæne model
* Analyseklassediagram
* Black box sekvensdiagram
* Systemfunktionskontrakter
* White box sekvensdiagram
* Rapporten (Analyse og design)  

Blev færdig med:
* Domæne model

**Agenda for next group meeting:** 
* Vejledermøde med Parisa i morgen kl.10

***

# Summary of group meeting on 19/10 - 2020
**Time:** kl.8:30 - kl.16

**Present:** Alle

**Summary:**  
Arbejdede med planlægningen af første sprint - blev opsat på ZenHub.  
Snakkede om hvilken database, som vi skulle arbejde med, så kom vi frem til at arbejde med en relationel database.   
Oplæg fra Laust og Kas omkring GitHub og ZenHub.    
_Naming Convention: https://namingconvention.org/git/_  

Arbejdede og færdiggjorde use cases(detaljerede) og use case diagram(detaljerede).   
Arbejdede på Verb/Noun analyse og færdiggjorde den.     

***

# Summary of group meeting on 12/10 - 2020
**Time:** kl.9 - kl. 10

**Present:** Alle
(Lise mødte kl.9:15)

**Summary:**   
Arbejdede på ICPS afleveringen part A til den 4. november.   
Afleverede inceptionsdoukumentet.      

***

# Summary of group meeting on 9/10 - 2020
**Time:** kl.8:30 - kl.15

**Agenda:** 
* 8:30 Hvordan skal vi arbejde over ferien, hvis i det hele taget.
* Aftal omkring TA
* Evaluer gruppen og arbejdet indtil videre.
* Skriv feedback til gruppe 4
* Begynd rettelser i vores dokument
* 14:30 Feedbackmøde med gruppe 4

**Present:** Alle

**Summary:** 
Aftalt næste møde - for at arbejde på TA og færdiggørelse af inceptionsdokumentet.  

Evaluerede gruppearbejdet - og blev enig om: 
* Mindre Tant og fjas
* Bedre til at lade hinanden snakke

Arbejdede på review af gruppe 4.  
Snakkede om hvordan vi vil benytte Docker - microservices architecture.   
Snakkede om det tilsendte review fra gruppe 4.  
Tilpassede inceptionsdokument ud fra review af grupperne og vejleder.  
Afholdt review møde med gruppe 4 - kl. 14 - 14:45.  

**Agenda for next group meeting:** 
* Aftalt næste møde d. 15/10 kl.9 

***

# Summary of group meeting on 5/10 - 2020
**Time:** kl.14:15 - kl.15:30

**Present:** Alle

**Summary:** 
Møde med gruppe 2 for at gennemgå review af hinandens dokumenter.  

***

# Summary of group meeting on 2/10 - 2020
**Time:** kl.8:30 - kl. 16
Pause: kl. 10 - 11 for at mødes på uni.
Pause: kl. 12 - 14 for at nå hjem efter møde på uni.
 
**Present:** Alle

**Summary:** 
* Gruppen arbejdede med Beer simulator fra kl. 11 - 12.
* Efter kl. 14 gik gruppen i gang med at lave review for gruppe 2.

Fra Simulatoren ved vi nu:
* MachSpeed er tilsvarende products per minute.
* CurMachSpeed er ikke tilsvarende MachSpeed.
* Refill sker på alt inventory (der er ikke meget down time). 

***

# Summary of group meeting on 25/9 - 2020
**Time:** kl.8:30 - kl.14:30

**Present:** Alle

**Summary:** 
* Gruppen snakkede om forslaget og arbejdet fra sidste møde.
* Lise blev opdateret på gruppens arbejde i forrige uge.
* Udsætter oplægget om Git/Zen Hub til det bliver relevant.
* Snakkede om der skulle tilføjes et opslags felt - for at kunne forklarer begreber, osv.
* Iterations og sprint planlægning.
* Gruppen fortsatte arbejdet med projekt forslaget.
* Gruppen har besluttet, at forkortelser skrives på følgende måde: fulde navn (forkortelse).

**Agenda for next group meeting:** 
* Working in the Lab with the simulator (fra kl.11 - 12).
***

# Summary of group meeting on 18/9 - 2020
**Time:** kl.8:30 - kl.15.00

**Present:** Anders, Christopher, Laust, Teis, Nichlas

**Summary:** 
* Vejledermøde med Parisa fra 09.00-09.35. Hun kunne ikke svare på alle spørgsmål, men ville følge op. Ydermere vil hun gerne modtage fremtidige spørgsmål senest 2 dage før mødet, så hun har mulighed for at få svar fra andre. Vejlederaftalen blev fremsendt og diskurteres til næste møde.
* Parisa foreslog at vi laver en timeline, så vi kan holde hinanden op på selv valgte deadlines, samt at hun kan hjælpe os med at overholde den samlede tidsfrist.
* Gruppen startede på Project Foundation Draft i Overleaf og udvalgte punkter at skrive om. Der skal fortsættes på dette i næste uge, inden aflevering d. 2. oktober.

**Agenda for next group meeting:** 
*   Oplæg om Git/Zen fra Laust og Kas
***

# Summary of group meeting on 11/9 - 2020
**Time:** kl.8 - kl.11:30

**Present:** Alle

**Summary:** 
* Vejledermøde kommer til at ligge om fredagen fra kl.9-10.  
* Snakkede om arbejdsfordelingen - blev ikke enig om noget på følgende tidspunkt. Gruppen prøver derfor at følge planlægningen og have projektdag om fredagen.  
* Snakkede om GitHub og ZenHub, som Laust og Kas vil lave et oplæg omkring til næste gruppemøde.  
Gruppen arbejde på:
* forventninger til vejleder og fik lavet en vejlederaftale. Vejlederaftalen vil blive printet ud til første vejledermøde.  
* Samarbejdsaftalen - blev færdiggjort.  
* Scrum og Unified Process.

**Agenda for next group meeting:** 
* Oplæg fra Laust og Kas

**Notes:**
* Project foundation draft is due on October 2nd
* Deadline for completing the project review is October 9th
* Final Project Foundation is due on October 18th