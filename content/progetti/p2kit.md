---
title: "p2kit"
weight: 1
gruppo: strumenti
description: "Project management in ottica PRINCE2® dentro Claude Code: una skill per processo, documenti versionati nel repository, una scrivania con tutti i progetti."
---

**Il problema.** I metodi di project management funzionano, ma i loro documenti tendono a vivere
lontano dal lavoro vero: in un Word che nessuno riapre, in uno strumento a parte che nessuno
aggiorna. Il codice intanto va avanti per conto suo.

**Cosa fa.** Porta il project management nel repository del progetto. Ogni processo PRINCE2 è una
skill di Claude Code: Claude scrive la bozza del Project Brief, del piano o del report a partire da
quello che gli racconto, e io decido. I documenti stanno in `.pm/`, versionati con git insieme al
codice. Una scrivania mostra tutti i progetti insieme: stadio, tolleranze, rischi, blocchi, chi è
sovraccarico.

**Come si collega.** È il centro della suite. Le issue e le pull request che forge-desk segue ogni
giorno si raggruppano nei work package dello stadio; le ore che timesheet e forge-desk scrivono nel
registro locale diventano il timesheet del progetto, e quindi il consuntivo da mettere accanto
alle stime e alla tolleranza sullo sforzo.

**Perché mi piace.** Il metodo resta leggero quando il progetto è piccolo, e i documenti non si
staccano mai dal codice di cui parlano.

- Codice: [github.com/dgpaci/p2kit](https://github.com/dgpaci/p2kit)
- Documentazione: [p2kit.readthedocs.io](https://p2kit.readthedocs.io/en/latest/)

*Allineato a PRINCE2®, non affiliato né approvato da PeopleCert o AXELOS. PRINCE2® è un
marchio registrato di PeopleCert.*
