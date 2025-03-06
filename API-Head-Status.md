# Documentazione API Head Status

Questa documentazione descrive l'endpoint API `HeadStatusApi` che permette di ottenere lo stato operativo di una specifica "testa" (head) identificata dal parametro numerico `head_id`.

CR6 schema
+--------------+--------------+--------------+
| Head A       | Head B       | Head C       |
|              |              |              |
| head_id 0    | head_id 2    | head_id 4    |
+--------------+--------------+--------------+
| Head F       | Head E       | Head D       |
|              |              |              |
| head_id 1    | head_id 3    | head_id 5    |
+--------------+--------------+--------------+

CR4 schema
+--------------+--------------+
| Head A       | Head C       |
|              |              |
| head_id 0    | head_id 4    |
+--------------+--------------+
| Head F       | Head D       |
|              |              |
| head_id 1    | head_id 5    |
+--------------+--------------+

## Endpoint

```
GET /api/v1/head_status/<head_id>
```

### Parametri

- `head_id` (int): Identificativo numerico della testa. Deve essere compreso tra 0 e 5.

### Risposte

#### Successo (200 OK)

Se lo stato della testa è disponibile, restituisce i dettagli dello stato:

```json
{
    "status": "success",
    "message": "",
    "data": {
        // contenuto dello stato della testa recuperato dal sistema Redis
    }
}
```

#### Errore Client (400 Bad Request)

Se il parametro `head_id` è fuori dal range consentito (da 0 a 5):

```json
{
    "status": "error",
    "message": "Invalid head_id. Must be between 0 and 5.",
    "data": null
}
```

#### Risorsa Non Trovata (404 Not Found)

Se non è disponibile nessuno stato per la testa richiesta:

```json
{
    "status": "error",
    "message": "Head {head_id} not available",
    "data": null
}
```

---

## Metodi HTTP non consentiti

I seguenti metodi HTTP non sono supportati dall'endpoint e restituiranno `405 Method Not Allowed`:

- `POST`
- `PUT`
- `DELETE`
- `PATCH`

Esempio di risposta:

```json
{
    "message": "Method Not Allowed"
}
```

---

## Note Tecniche

- Il formato di risposta è JSON con indentazione a 4 spazi per una migliore leggibilità.
- Tutte le risposte hanno il `Content-Type: application/json`.

