/prompt-engineering
 sono uno studente di un itis e frequesto la classe 4. ho bisogno di un promt che permetta di creare un codice HTML CSS e JS che segua quello indicato nel documento.


Ecco un prompt pronto da usare (va bene sia con Claude che con altri modelli) per generare il sito a partire dal contenuto del tuo documento.

Tecnica usata: prompt combinato role + contextual + output specification — niente few-shot perché il compito è generativo e creativo, non di classificazione, quindi gli esempi rigidi limiterebbero la qualità del risultato. Dato che chiederai probabilmente più iterazioni (modifiche di stile, aggiunta di sezioni), ti conviene tenere traccia delle versioni.

Name:         sito_identita_digitale_v1
Goal:         Generare un sito web persuasivo (HTML+CSS+JS) rivolto a politici italiani/europei sull'identità digitale
Model:        claude-sonnet-4-6 (o altro LLM a scelta)
Temperature:  0.4          Token Limit: 8000
Top-K:        30           Top-P:        0.95

Prompt:
Agisci come uno sviluppatore web front-end esperto in landing page persuasive e comunicazione politica/istituzionale.

CONTESTO:
Devo realizzare un sito web il cui obiettivo è convincere i politici italiani ed europei a integrare maggiormente l'identità digitale nel proprio paese. Il pubblico target sono quindi decisori politici, non cittadini comuni: il tono deve essere autorevole, professionale e basato su argomentazioni concrete, non promozionale o "da consumatore".

Gli argomenti chiave da comunicare sono questi (riprendili tutti, riformulandoli in modo persuasivo e organizzato per sezioni tematiche, non come semplice elenco):
- maggiore sicurezza online
- tracciabilità delle responsabilità ("sappiamo chi fa cosa")
- contrasto ai crimini online (incitamento a delinquere, istigazione al suicidio, adescamento di minori)
- minor rischio di furto d'identità
- piattaforma digitale unificata e più sicura
- se gestita centralmente dallo Stato, nessun rischio di vendita dei dati a terzi
- accesso più semplice ai servizi pubblici, se ben organizzata
- un solo account per accedere a tutti i servizi, invece di decine di credenziali diverse

COMPITO:
Crea un sito web a pagina singola (one-page) composto da:
1. Una sezione hero con titolo d'impatto e sottotitolo che introduca il tema
2. Una sezione che spieghi il problema attuale (frammentazione, insicurezza, account multipli)
3. Una sezione con le motivazioni a favore dell'identità digitale, organizzate in card o blocchi tematici (sicurezza, contrasto al crimine, servizi pubblici, account unico, controllo statale dei dati)
4. Una sezione conclusiva con una call to action rivolta esplicitamente ai decisori politici (es. "Agisci ora", "Porta questa proposta in Parlamento")
5. Un footer semplice

REQUISITI TECNICI:
- Output: un unico file HTML con CSS e JavaScript inclusi (tag <style> e <script> interni)
- Design moderno, pulito, responsive (mobile-first), con una palette seria/istituzionale (es. blu, bianco, grigio scuro)
- Usa JavaScript vanilla per: animazioni leggere allo scroll (fade-in delle sezioni) e un menu di navigazione fisso che scorre in modo fluido (smooth scroll) tra le sezioni
- Non usare framework esterni (no Bootstrap, no librerie JS) a meno che non lo richieda esplicitamente il font (va bene collegare Google Fonts)
- Il codice deve essere ben commentato, perché è per un progetto scolastico (ITIS, classe 4) e deve poter essere capito e modificato facilmente

FORMATO OUTPUT:
Restituisci solo il codice del file HTML completo, pronto da salvare ed eseguire, senza spiegazioni aggiuntive prima o dopo, a meno che non ti chieda esplicitamente di commentare le scelte fatte.

Notes:
Temperatura 0.4 perché serve un minimo di creatività nella scrittura persuasiva e nel design, ma senza eccessi (resta codice funzionante). Se il risultato esce troncato, alza il Token Limit a 12000: un file HTML+CSS+JS completo può superare facilmente gli 8000 token.