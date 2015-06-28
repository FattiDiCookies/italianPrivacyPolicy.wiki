**Benvenuti nel wiki di FDC**<br>
In queste pagine troverete alcuni consigli utili sulle modalità di partecipazione al progetto, nonché la documentazione per l'uso del nostro tool.

## Cosa sapere per poter collaborare.

In questa fase organizzativa del progetto è bene darsi qualche regola iniziando magari dal dare qualche linea guida sull'utilizzo di GitHub per chi non è molto pratico di questo eccezionale strumento.

Inseriamo qui alcuni articoli in Italiano su come usare GitHub:

[Usare le Pull Request](http://www.msdevel.com/2014/08/usare-pull-request-github/)

## Per una collaborazione semplice ed efficiente
Alcune norme per la collaborazione 

### Committare file nel repository con estrema cura
Committare dei file nel repository è un'operazione delicata, da fare con molta attenzione e solamente quando necessario. Coloro che godono del diritto di scrittura devono seguire scrupolosamente le regole git come ad esempio:
* **ricordare di sincronizzare sempre** il progetto prima di ogni commit;
* **non sovrascrivere parti altrui** senza prima aver discusso la modifica in una issue specifica e mai senza autorizzazione di uno degli amministratori del progetto;
* **è possibile uplodare nuovi file da proporre al team nella directory denominata _"bozze"_**, usando anche delle subdirectory. Ricordarsi di aprire una issue specifica in merito associandogli le label "bozza", "new" e "discussione richiesta";
* qualora il materiale che si intende proporre all'attenzione del team fosse inseribile direttamente in una issue, come ad esempio parti di testo delle policy, è bene ricorrere a questa soluzione e non ad un commit nel repository. Anche in questo caso applicare le label "bozza", "new" e "discussione richiesta";

Due link per chi si avvicina per la prima volta a git:
* [git - la guida tascabile] (http://rogerdudler.github.io/git-guide/index.it.html)  per avere una priam infarinatura
* [il manuale completo in inglese] (https://git-scm.com/book/en/v2) sul sito trovate anche il link alla traduzione italiana della versione precedente

### Scrivere in Markdown
Chi propone parti di documenti legali, quindi semplicemente del testo e non codice, dovrebbe aver cura di uplodare solo file in formato markdown (.md) in modo che siano facilmente leggibili ed editabili direttamente da GitHub.<br>
Per chi non conosce la sintassi (semplicissima) markdown consigliamo questa guida base:<br>
[https://help.github.com/articles/markdown-basics/](https://help.github.com/articles/markdown-basics/)

### Usare i marcatori per i testi dinamici
Dato che lo scopo di questo progetto è creare, oltre ai testi delle policy, anche un tool di configurazione è necessario che i testi dinamici delle policy, come il nome e/o l'url del sito e altri dati, vengano scritti nelle policy con dei marcatori specifici che non devono essere cambiati. I marcatori da utilizzare sono:
* **\[\[URL SITO\]\]** *URL del sito ES: http://example.org* 
* **\[\[NOME SITO\]\]** *Nome del sito ES: Example.org*
* **\[\[SOCIETA-RESPONSABILE\]\]** *Ragione sociale della società responsabile del trattamento dei dati personali ES: Società raccolta patate s.n.c*
* **\[\[INDIRIZZO\]\]** *Indirizzo della società responsabile del trattamento dei dati personali ES: Via dalle Scatole 9, 00000 Scatolonia - Italia*
* **\[\[PIVA\]\]** *Numero di Partita Iva della società responsabile del trattamento dei dati personali*
* **\[\[NOME E COGNOME DEL RESPONSABILE\]\]** *Nome e cognome del responsabile del trattamento dei dati personali ES: Mario Rossi*
* **\[\[EMAIL DI CONTATTO\]\]** *Indirizzo email del sito ES: info@nomesito.com*
* **\[\[DATI PERSONALI\]\]** *Elenco dei dati personali raccolti ES: nome e cognome, indirizzo e-mail, ecc...*
* **\[\[SCOPI RACCOLTA DATI\]\]** *Scopi della raccolta dei dati personali raccolti*
* **\[\[PRIVACY-POLICY\]\]** *Indirizzo della privacy policy*
* **\[\[COOKIE-POLICY\]\]** *Indirizzo della cookie policy*

**Questa lista potrebbe cambiare in qualsiasi momento, ricordati di ricontrollarla prima di compilare documenti** 

### Usare e tenere sotto controllo le ISSUES
Le [issues](https://github.com/FattiDiCookies/italianPrivacyPolicy/issues) sono il sistema migliore per discutere delle parti del progetto.<br>
Qualsiasi modifica del progetto dovrebbe passare prima per il vaglio del team e il modo di farlo sono proprio le issues.<br>
Abbiamo inserito delle label da associare ad ogni issues in modo da rendere più semplice la consultazione.<br>
**Per agevolare il lavoro di tutti, i membri del team dovrebbero tenere sotto controllo le issue costantemente**

[Link alle ISSUES del progetto](https://github.com/FattiDiCookies/italianPrivacyPolicy/issues)