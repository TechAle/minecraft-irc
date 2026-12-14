---
name: Minecraft IRC
tagline: Una chat condivisa senza mantenere un server
description: Modulo che collega la chat di Minecraft a una chat pubblica via WebSocket, con un bot Discord che fa da ponte. Nessun server da mantenere, e il protocollo JSON della chat è gestito da un client WebSocket scritto a mano.
highlight: WebSocket · JSON · ponte Discord
stack:
  linguaggi: [Java]
types: [tool, api]
priority: 5
status: finished
start_date: 2021-11
end_date: 2021-11
---

Una chat condivisa tra Minecraft e Discord senza mantenere un server, usando una chat pubblica come trasporto.

## Contesto

Nell'ecosistema di GS++ serviva un modo per parlare tra persone che giocavano su server diversi. Un IRC vero richiede un server da mantenere, e per un progetto personale era troppo: la soluzione è stata usare **hack.chat**, una chat pubblica ed effimera che vive nel browser e parla WebSocket, come canale di trasporto.

In pratica: nessun server mio, solo un client che si connette a una stanza e scambia messaggi. La chat diventa l'infrastruttura.

## Il mio ruolo

Progetto personale, interamente mio: il modulo lato Minecraft, il client WebSocket, il protocollo dei messaggi e il bot Discord.

## Cosa fa

- **Chat dentro Minecraft**: un modulo del client intercetta i messaggi in uscita e li manda alla stanza; quelli in arrivo finiscono nella chat di gioco, colorati per autore.
- **Comandi**: un prefisso configurabile distingue i messaggi destinati alla chat esterna da quelli normali, e si può scegliere di mandare tutto.
- **Connessione WebSocket**: il client apre il socket verso la chat pubblica, invia il join con un nickname e gestisce i messaggi JSON del protocollo.
- **Ponte Discord**: un bot separato legge il canale IRC su Discord e inoltra i messaggi nella stanza; un webhook fa il percorso inverso, così chi è su Discord e chi è su Minecraft si leggono.

## Architettura

Il modulo `IRC` vive dentro il client e usa le sue impostazioni (colore, prefisso, modalità "sempre attiva"). La connessione è in `WebsocketClientEndpoint`, un endpoint JSR-356 con callback di apertura, messaggio e chiusura.

Il protocollo è JSON: join con nickname, messaggi di chat, notifiche di chi entra ed esce. Il bot Discord è un'applicazione separata con JDA, che ascolta il canale e inoltra nella stanza, mentre il ritorno passa da un webhook.

## Scelte tecniche

- **Una chat pubblica come trasporto**: zero infrastruttura da mantenere, a costo di dipendere da un servizio di terzi che può cambiare o sparire. Per un progetto personale era il compromesso giusto.
- **WebSocket invece di polling**: i messaggi arrivano quando ci sono, senza interrogare il servizio ogni secondo.
- **Chat dentro il client invece di un'app separata**: si usa dove si gioca, quindi una finestra in più sarebbe stata solo un modo per non usarla.
- **Stato della connessione sincronizzato**: la socket vive su un thread di rete e il client la usa dal thread di gioco, quindi l'accesso è protetto da un blocco sincronizzato per evitare di leggere una connessione a metà.

## Stato e limiti

Modulo incompleto: era un esperimento dentro GS++, e con la chiusura del client si è fermato anche questo.

I limiti: dipende da un servizio pubblico che non garantisce niente, non ha autenticazione né moderazione, e il ponte Discord richiede un bot configurato a mano. È un prototipo che dimostra l'idea, non un servizio.
