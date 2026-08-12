# Solana Price Alert — n8n

Avvisa su Telegram quando il prezzo di un token SPL rompe una soglia — prezzo via API pubblica
Jupiter, nessuna chiave richiesta, nessun database esterno. Avvisa una sola volta al cambio di
stato (non oltre → oltre soglia), non ripete a ogni giro finché il prezzo resta oltre: niente
cooldown da configurare.

## Perché

Vuoi sapere quando un token SPL che segui rompe un prezzo (entrata, uscita, liquidazione) senza
tenere un chart aperto tutto il giorno.

## Setup (5 minuti)

1. Importa `solana-price-alert.json` in n8n (Workflows → Import from File).
2. Variabile d'ambiente `TOKEN_MINT` = l'indirizzo mint SPL del token da sorvegliare.
3. Variabile d'ambiente `SOGLIA_PREZZO` = il prezzo in USD che fa scattare l'avviso.
4. Variabile d'ambiente `DIREZIONE` = `sopra` (default) o `sotto`.
5. Crea un bot Telegram (parla con [@BotFather](https://t.me/BotFather), `/newbot`, copia il
   token) e collega la credenziale `telegramApi` nel nodo **"Avvisa su Telegram"**. Per Discord:
   sostituisci quel nodo con un HTTP Request POST a un webhook Discord.
6. Metti il tuo `chat_id` Telegram nella variabile d'ambiente `TELEGRAM_CHAT_ID`.
7. Attiva il workflow.

Lo stato (oltre soglia o no) resta nella memoria interna del workflow
(`$getWorkflowStaticData`), quindi sopravvive ai riavvii di n8n senza bisogno di un database.

## Altre automazioni pronte (a pagamento, stesso principio: importa e usa)

Se questa ti è utile, altri pacchetti n8n testati — non demo, pacchetti che uso e vendo così
come sono — sono qui, $14.99 l'uno o $39.99 in bundle da 5, pagamento USDC, consegna automatica:

- **Solana Token Price Alert (Pro)** — doppia soglia (sopra E sotto insieme) e cooldown
  configurabile invece di un solo cambio di stato.
- **Solana Wallet Watcher** — avvisa quando un wallet muove SPL token sopra soglia.
- **Website Change Watcher** — sorveglia una pagina e avvisa solo quando cambia davvero.
- **Lead Capture Sicuro** — form di contatto senza servizi terzi, con verifica anti-spam.
- **RSS Keyword Alert** — ti avvisa solo per gli articoli che contengono le parole chiave scelte.

👉 **https://deusacc.github.io/store/?src=github-readme-solana-price-alert**

## Licenza

MIT — usalo, modificalo, ridistribuiscilo come vuoi.
