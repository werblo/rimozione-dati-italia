# Rimozione dati personali (Italia)

Skill per Claude che aiuta chi vive in Italia a ridurre telefonate commerciali, dati visibili online e spam, con strumenti gratuiti: Registro delle Opposizioni, richieste GDPR, rimozione da Google e reclamo al Garante.

> **In English:** a free Claude skill that helps people in Italy cut telemarketing calls, exposed personal data and spam, using the national opt-out registry, GDPR requests and complaints to the Italian data protection authority. The skill and its templates are in Italian; requests to foreign data brokers are sent in English.

**[Scarica la skill](https://github.com/werblo/rimozione-dati-italia/raw/main/rimozione-dati-italia.skill)** · [Come si usa](#uso) · [Non hai Claude?](#senza-claude)

## Esempio

Conversazione abbreviata, con persona e fornitore inventati.

> **Tu:** Voglio togliere i miei dati
>
> **Claude:** Cosa vuoi togliere? Telefonate, dati visibili online, email o tutto?
>
> **Tu:** Telefonate
>
> **Claude:** Che tipo di chiamate ricevi?
>
> **Tu:** Luce e gas, quasi ogni giorno
>
> **Claude:** Allora partiamo dal Registro delle Opposizioni e dai tuoi fornitori. I broker in questo caso incidono poco. Nella posta ho trovato un contratto con Energia Esempio. Ecco il piano:
>
> | Cosa | Chi |
> |---|---|
> | Iscrizione al Registro delle Opposizioni | Tu, con una telefonata dal tuo numero |
> | Revoca del marketing a Energia Esempio | Io, dopo il tuo ok |
> | Diario delle chiamate | Tu segni, io preparo le richieste |
>
> Il contratto resta attivo: si ferma solo la pubblicità. Questo è il testo per Energia Esempio [...]. Lo invio?
>
> **Tu:** Sì
>
> **Claude:** Inviata. Hanno un mese per rispondere. Ho segnato la scadenza nel registro e controllo la posta ogni lunedì.

## Come funziona

1. **Telefonate:** Registro delle Opposizioni, revoca dei consensi ai fornitori, uscita dagli elenchi, diario per risalire a chi ha venduto il numero.
2. **Dati visibili:** ricerca, richiesta al sito, poi Google.
3. **Email:** disiscrizioni e richieste sull'origine dei dati.

Le email partono solo dopo l'ok dell'utente su testo e destinatari.

Dopo il primo invio, un controllo automatico ogni lunedì legge le risposte, aggiorna il registro e avvisa delle scadenze. Non invia nulla e si può escludere o fermare in qualsiasi momento.

## Uso

1. Scarica `rimozione-dati-italia.skill`.
2. Caricala tra le skill nelle impostazioni di Claude.
3. Scrivi: *"Voglio togliere i miei dati"*.

Claude chiede cosa vuoi togliere e che tipo di chiamate ricevi, poi parte da quello che serve di più: cerca, prepara le richieste e le invia dopo il tuo ok. I moduli web li compila lui e li invii tu. Poi controlla le risposte nella posta e tiene il registro delle scadenze.

| Serve | Per cosa | Se manca |
|---|---|---|
| App Claude con skill attive | Tutto | |
| Connettore email (es. Gmail) | Inviare e leggere le risposte | Claude prepara i testi da copiare |
| Browser interno di Claude o Chrome | Moduli web | Claude dà link e valori da inserire |

## Senza Claude

I testi e le istruzioni si possono usare anche a mano:

- [Fermare le telefonate](rimozione-dati-italia/references/telefonate.md): Registro delle Opposizioni, fornitori, elenchi
- [Testi delle email](rimozione-dati-italia/references/testi-email.md): da copiare e completare
- [A chi scrivere](rimozione-dati-italia/references/destinatari.md): contatti privacy

## Cosa resta a te

Iscrizione al Registro delle Opposizioni, CAPTCHA, firme, documenti, invio del reclamo al Garante.

## Privacy

La skill non contiene dati personali e non invia nulla agli autori. I tuoi dati vanno a Claude e ai destinatari che approvi. Usala solo per te o per chi ti ha autorizzato.

## Limiti

- I call center illegali ignorano Registro e GDPR.
- I contatti sono stati controllati il 31/12/2026 e possono cambiare. Quelli non verificati sono segnalati.
- Non è consulenza legale.

## Stato

Provati su un caso reale: domande iniziali, ricerche, controllo dei contatti, testi, invio, compilazione di un modulo, lettura delle risposte, registro. Da provare: link di conferma, controllo settimanale, solleciti.

## Contribuire

Mancano soprattutto destinatari italiani. Apri una issue o una pull request con nome, contatto privacy, link all'informativa e data del controllo. Non inserire dati personali.

## Crediti

Adattamento per l'Italia di [data-broker-opt-out-skill](https://github.com/ghostayame/data-broker-opt-out-skill) di ghostayame (MIT). Alcuni contatti da [data-brokers-list](https://github.com/cvs0/data-brokers-list) di cvs0 (MIT).

Licenza MIT. Progetto indipendente, non affiliato ad Anthropic né alle aziende citate.
