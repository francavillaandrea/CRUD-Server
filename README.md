# CRUD Server

Applicazione web per consultare e gestire collezioni e documenti MongoDB tramite le operazioni CRUD. Il progetto include una dashboard per esplorare i dati e un server API che la serve.

## Tecnologie

- **Backend:** Node.js, TypeScript, Express 5 e driver MongoDB.
- **Esecuzione TypeScript:** `tsx`.
- **Frontend:** HTML, CSS e JavaScript, con jQuery, Bootstrap 4 e Font Awesome.
- **Database:** MongoDB.

## Avvio

È richiesto Node.js 24.22.3 e un'istanza MongoDB raggiungibile. Configurare nel file `.env` nella cartella principale:

```env
PORT=3000
DBNAME=nome_database
CONNECTION_STRING=mongodb://localhost:27017
```

Installare le dipendenze e avviare il server:

```bash
npm install
npm start
```

La dashboard viene servita sulla porta configurata. Le API CRUD sono disponibili sotto `/api`, ad esempio `GET /api/getCollections` e `GET /api/:collection`.
