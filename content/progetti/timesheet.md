---
title: "timesheet"
weight: 3
gruppo: strumenti
description: "Un orologio di progetto dentro Claude Code: dici su cosa stai lavorando, lui segna l’ora. Il tempo finisce nei timesheet di p2kit."
---

**Il problema.** A fine giornata, o peggio a fine mese, ricostruire dove sono finite le ore è un
esercizio di memoria creativa. E senza ore vere un consuntivo vale quanto una stima.

**Cosa fa.** Basta dire su quale progetto comincio e quando passo a un altro: `/ts webshop`,
`/ts admin`, `/ts stop`. L’orologio segna inizio e fine, la barra di stato di ogni sessione mostra
il progetto in corso e il tempo di oggi. Un pannello di Claude Desktop fa vedere la giornata a
schede, una per progetto, con le sessioni da correggere; un report nel browser dà giorno,
settimana e mese.

**Come si collega.** Le ore finiscono in un registro locale condiviso con gli altri due strumenti.
Lì forge-desk scrive il tempo delle sessioni di sviluppo con Claude, timesheet il mio: i due conti
restano separati e non si sommano mai. p2kit legge quel registro e lo trasforma nel timesheet del
progetto, cioè nel consuntivo da confrontare con le stime.

**Perché mi piace.** Il tempo si segna nel momento in cui succede, non lo si ricostruisce dopo.

- Codice e guida: [github.com/dgpaci/timesheet](https://github.com/dgpaci/timesheet)
