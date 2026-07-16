# Ads Fundraising Skills

Due skill per AI (Claude, ChatGPT e qualsiasi assistente che supporti le skill in formato Markdown) dedicate all'**advertising per il non profit italiano**, costruite su dati reali:

| Skill | Cosa copre | Fonte dati |
|---|---|---|
| [`meta-ads-fundraising-copy`](skills/meta-ads-fundraising-copy/SKILL.md) | **Copy** per inserzioni Facebook/Instagram: donazioni, 5x1000, emergenze, ricorrenti, volontari, eventi, lasciti | Corpus di inserzioni reali attive di ONP italiane (Meta Ad Library, 2026), verificate una per una |
| [`google-ads-fundraising`](skills/google-ads-fundraising/SKILL.md) | **Copy + creatività** per Google Ads: annunci di ricerca, schede locali, video YouTube, struttura Ad Grants, evergreen vs stagionale | 14.726 creatività di 825 ONP italiane (Google Ads Transparency Center, 2026) + card reali degli annunci |

## Come usarle

**Claude Code / Claude.ai (Progetti)**: copia il contenuto di `SKILL.md` nelle istruzioni del progetto, oppure aggiungi la cartella `skills/` al tuo repo e richiamala.

**Qualsiasi AI**: incolla il contenuto della skill nel contesto prima di chiedere il copy. Esempio di prompt:

> Usa la skill qui sotto. Scrivi 3 varianti di inserzione Meta per la campagna 5x1000 di un ente che si occupa di assistenza domiciliare oncologica, CF 01234567890.

## Cosa le rende diverse

Non sono best practice generiche tradotte dall'inglese. Ogni pattern viene da **annunci italiani realmente pubblicati e mantenuti a pagamento** da organizzazioni non profit: strutture, esempi citati, numeri di corpus (lunghezze, emoji, stagionalità, formati, durata media delle creatività) e gli errori ricorrenti da evitare.

Gli esempi citati provengono da inserzioni pubbliche visibili nelle librerie di trasparenza di Meta e Google; i diritti sui testi originali restano delle rispettive organizzazioni.

## Dati

Le skill nascono dal dataset di [apiterzosettore.it](https://apiterzosettore.it): fundraising & marketing intelligence su 149.564 enti del terzo settore italiano.

## Licenza

MIT — vedi [LICENSE](LICENSE).
