---
title: "forge-desk"
weight: 2
gruppo: strumenti
description: "Una sola vista su issue e pull request sparse tra GitHub e Forgejo, ordinate per una domanda: chi deve muoversi adesso?"
---

**Il problema.** Ogni mattina la stessa domanda: cosa aspetta me e cosa sto aspettando dagli altri?
Le risposte erano sparse su due forge diverse, GitHub e Forgejo, e su decine di repository. Le
notifiche dicono cosa è successo, non chi deve fare la prossima mossa.

**Cosa fa.** È un pannello laterale di Claude Desktop che mette tutto in una griglia e dà a ogni
riga uno stato: da fare, in review, in attesa, bloccato da più di sette giorni, pronto da mergiare.
Da ogni riga parte un’azione: risolvere, revisionare, sollecitare, chiedere un riassunto. Claude
prepara, io confermo: non pubblica niente senza il mio ok.

**Come si collega.** È il livello operativo della suite: dove p2kit ragiona per stadi e work
package, forge-desk guarda le singole issue e pull request di cui sono fatti. In più misura quanto
durano le sessioni di sviluppo con Claude e le scrive nel registro delle ore che timesheet
condivide e da cui p2kit ricava i timesheet di progetto.

**Perché mi piace.** Tiene sotto controllo il flusso di un team senza bisogno di riunioni per
chiedersi “a che punto siamo?”.

- Codice: [github.com/dgpaci/forge-desk](https://github.com/dgpaci/forge-desk)
- Documentazione: [forge-desk.readthedocs.io](https://forge-desk.readthedocs.io/en/latest/)
