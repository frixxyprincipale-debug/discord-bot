# 🤖 Discord Advanced Bot — Guida Completa

Bot Discord avanzato con **sistema ticket**, **moderazione** e **dashboard web** integrata.

---

## 📁 Struttura del Progetto

```
discord-bot/
├── src/
│   ├── index.js                    # Entry point principale
│   ├── commands/
│   │   ├── tickets/
│   │   │   ├── setupTicket.js      # /setup-ticket + handler menu
│   │   │   └── ticketButtons.js    # Pulsanti chiudi/trascrizione
│   │   ├── moderation/
│   │   │   ├── ban.js              # /ban
│   │   │   ├── kick.js             # /kick
│   │   │   ├── clear.js            # /clear
│   │   │   └── timeout.js          # /timeout
│   │   └── utility/
│   │       ├── config.js           # /config
│   │       └── sendEmbed.js        # /send-embed
│   ├── events/
│   │   ├── ready.js                # Evento: bot online
│   │   └── interactionCreate.js    # Dispatcher interazioni
│   ├── handlers/
│   │   ├── commandHandler.js       # Carica comandi
│   │   ├── eventHandler.js         # Carica eventi
│   │   └── deployCommands.js       # Script deploy slash commands
│   ├── models/
│   │   ├── GuildConfig.js          # Config per server
│   │   ├── Ticket.js               # Modello ticket
│   │   └── ModLog.js               # Log moderazione
│   └── utils/
│       └── helpers.js              # Funzioni condivise
├── dashboard/
│   ├── server.js                   # Server Express + Passport
│   ├── routes/
│   │   ├── auth.js                 # OAuth2 Discord
│   │   ├── dashboard.js            # Pagine web
│   │   └── api.js                  # API JSON real-time
│   ├── views/
│   │   ├── landing.ejs             # Pagina di login
│   │   ├── dashboard.ejs           # Home statistiche
│   │   ├── guilds.ejs              # Selezione server
│   │   ├── settings.ejs            # Impostazioni server
│   │   ├── error.ejs               # Pagina errore
│   │   └── partials/
│   │       ├── header.ejs          # Layout header + sidebar
│   │       └── footer.ejs          # Layout footer
│   └── public/
│       ├── css/dashboard.css       # Stile dashboard
│       └── js/dashboard.js         # JS real-time updates
├── .env.example                    # Template variabili d'ambiente
├── package.json
└── README.md
```

---

## 🚀 Setup e Installazione

### 1. Prerequisiti
- Node.js **v18+**
- MongoDB (locale o [MongoDB Atlas](https://cloud.mongodb.com) gratuito)
- Un'app su [Discord Developer Portal](https://discord.com/developers/applications)

### 2. Clona e installa le dipendenze
```bash
git clone <repository>
cd discord-bot
npm install
```

### 3. Configura le variabili d'ambiente
```bash
cp .env.example .env
# Apri .env e compila tutti i campi
```

### 4. Configura il Discord Developer Portal
Nel tuo **Application > OAuth2**:
- Aggiungi Redirect URL: `http://localhost:3000/auth/discord/callback`
- Abilita **`bot`** e **`applications.commands`** scope
- Abilita nel bot: `PRESENCE INTENT`, `SERVER MEMBERS INTENT`, `MESSAGE CONTENT INTENT`

### 5. Deploy dei comandi Slash
```bash
npm run deploy-commands
```
> ⚡ I comandi vengono registrati solo sul tuo server (istantanei in sviluppo).  
> Per produzione, modifica `deployCommands.js` usando `Routes.applicationCommands()`.

### 6. Avvia il bot
```bash
npm start
# oppure per sviluppo con auto-reload:
npm run dev
```

---

## 📌 Comandi Slash Disponibili

| Comando | Descrizione | Permesso richiesto |
|---|---|---|
| `/setup-ticket` | Invia il pannello ticket nel canale | Amministratore |
| `/config view` | Visualizza la configurazione bot | Amministratore |
| `/config log-channel` | Imposta canale log moderazione | Amministratore |
| `/config staff-role` | Imposta ruolo staff ticket | Amministratore |
| `/config ticket-log` | Imposta canale log ticket chiusi | Amministratore |
| `/ban` | Banna un utente | Ban Members |
| `/kick` | Espelle un utente | Kick Members |
| `/clear` | Cancella messaggi in blocco | Manage Messages |
| `/timeout` | Mette in timeout un utente | Moderate Members |
| `/send-embed` | Invia un embed personalizzato in un canale | Manage Messages |

---

## 🎫 Flusso del Sistema Ticket

```
Utente clicca menu → Canale privato creato → Embed benvenuto
                                                    ↓
                        [Chiudi Ticket 🔒]   [Salva Trascrizione 📄]
                               ↓                      ↓
                    Trascrizione nel log      File HTML inviato in DM
                    Canale eliminato (5s)     + nel canale log
```

---

## 🌐 Dashboard Web

| URL | Descrizione |
|---|---|
| `http://localhost:3000/` | Landing page / Login |
| `http://localhost:3000/dashboard` | Home con statistiche |
| `http://localhost:3000/dashboard/guilds` | Selezione server |
| `http://localhost:3000/dashboard/settings/:guildId` | Impostazioni server |
| `http://localhost:3000/api/stats` | API statistiche JSON |
| `http://localhost:3000/api/tickets` | API lista ticket JSON |
| `http://localhost:3000/api/modlogs` | API log moderazione JSON |

---

## 🔐 Configurazione OAuth2 Dashboard

Per il login con Discord, nella tua app Discord Developer Portal:
1. Vai su **OAuth2 → General**
2. Aggiungi redirect: `http://localhost:3000/auth/discord/callback`
3. Copia `CLIENT_ID` e `CLIENT_SECRET` nel file `.env`

---

## 🛠️ Estendere il Bot

### Aggiungere un nuovo comando
1. Crea `src/commands/<categoria>/mioComando.js`
2. Esporta `{ data: SlashCommandBuilder, execute: async (interaction) => {} }`
3. Esegui `npm run deploy-commands`

### Aggiungere un nuovo evento
1. Crea `src/events/mioEvento.js`
2. Esporta `{ name: 'eventName', once: false, execute: async (...args) => {} }`
3. Il bot lo caricherà automaticamente al prossimo avvio

---

## 📝 Note Importanti

- **MongoDB Atlas** (gratuito): crea un cluster M0 su [cloud.mongodb.com](https://cloud.mongodb.com) e usa la connection string nel `.env`
- **Bulk delete limit**: Discord non permette di eliminare messaggi più vecchi di 14 giorni con bulk delete
- **Intents**: assicurati di abilitare tutti gli intent privilegiati nel Developer Portal
- **Produzione**: usa un process manager come **PM2** (`npm i -g pm2 && pm2 start src/index.js`)
