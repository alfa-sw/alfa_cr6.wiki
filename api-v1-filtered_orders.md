# Endpoint API: `/api/v1/filtered_orders`

L'endpoint `/api/v1/filtered_orders` permette di accedere a una serie di ordini filtrati basati su vari parametri.

## Metodo HTTP: `GET`

Questo metodo restituisce una serie di ordini che corrispondono ai criteri di filtro specificati.

### Parametri di Query:

- `last_hours_interval`: Un intervallo in ore, rispetto all'ora UTC corrente. Gli ordini modificati in questo intervallo di tempo saranno restituiti.
- `[altri attributi dell'ordine]`: Possibilità di filtrare gli ordini basandosi su qualsiasi attributo della classe `Order`.
    - `inner_status`: stato corrente dell'ordine,
    - `file_name`: nome del file di ordine
    - `description`: descrizione dell'ordine

### Struttura della Risposta:

L'endpoint restituisce un oggetto JSON che ha due attributi principali, `data` e `meta`.

- `data`: Un array di oggetti `Order`, ognuno dei quali include:
  - `type`: Tipo dell'oggetto, in questo caso "order".
  - `reserved`, `description`, `is_deleted`, `inner_status`, `date_modified`, `file_name`, `date_created`, `order_nr`, `id`: Vari attributi che rappresentano dettagli dell'ordine.
  - `json_properties`: Un oggetto che contiene ulteriori dettagli dell'ordine.
- `meta`: Un oggetto contenente il totale degli ordini restituiti dalla richiesta (`total`).

### Risposte d'Errore:

- `400 Bad Request`: Se non viene fornito alcun parametro di filtro, o se il valore di `last_hours_interval` non è un numero intero.

Esempio di risposta d'errore.

```json
{
    "error": "Bad Request, filter parameters are required"
}
```

### Esempio di Richiesta:

`GET /api/v1/filtered_orders?last_hours_interval=12&inner_status=DONE`

Questa richiesta restituirà tutti gli ordini modificati nelle ultime 12 ore e che hanno lo stato "DONE".

### Esempio di Risposta:

Se non ci sono ordini che corrispondono ai criteri di filtro, l'endpoint restituirà:

```json
{
    "data": [],
    "meta": {
        "total": 0
    }
}
```

Se la richiesta è riuscita, la risposta sarà simile a:

```json
{
    "data": [
        {
            "type": "order",
            "reserved": null,
            "description": "",
            "is_deleted": null,
            "json_properties": {
                "unknown_pigments": {},
                "ingredients": [
                    {
                        "pigment_name": "M20",
                        "weight(g)": 4.0,
                        "description": "-"
                    }
                ]
            },
            "inner_status": "DONE",
            "date_modified": "2023-07-20T09:32:37.163844",
            "file_name": null,
            "date_created": "2023-07-20T07:07:21.698657",
            "order_nr": 230720002000,
            "id": "b4cc4c80-5e3d-4d8a-9749-fe0c7c5374fb"
        }
    ],
    "meta": {
        "total": 1
    }
}
```
