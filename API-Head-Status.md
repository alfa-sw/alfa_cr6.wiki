# Documentazione API Head Status

Questa documentazione descrive l'endpoint API `HeadStatusApi` che permette di ottenere lo stato operativo di una specifica "testa" (head) identificata dal parametro numerico `head_id`.

### CR6 schema
| HEAD A <br>  head_id 0    | HEAD B <br>  head_id 2    | HEAD C <br>  head_id 4    |
|-------------|-------------|-------------|
| HEAD F <br>  head_id 1    | HEAD E <br>  head_id 3    | HEAD D <br>  head_id 5    |

### CR4 schema
| HEAD A <br>  head_id 0    | HEAD C <br>  head_id 4    |
|-------------|-------------|
| HEAD F <br>  head_id 1    | HEAD D <br>  head_id 5    |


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

#### Esempio

Macchina con IP 192.168.0.100
```
$ curl -X GET http://192.168.0.100:8090/api/v1/head_status/0
{
    "status": "success",
    "message": "",
    "data": {
        "status_level": "STANDBY",
        "cycle_step": 0,
        "error_code": 0,
        "cover_reserve": [],
        "cover_availability": [],
        "cover_enabled": [],
        "container_reserve": [],
        "container_availability": [],
        "container_enabled": [],
        "color_reserve": [],
        "container_presence": false,
        "autocap_status": true,
        "canlift_status": false,
        "doors_status": false,
        "clamp_position": 0,
        "recirculation_status": [],
        "stirring_status": [],
        "slave_status": [],
        "can_on_plate": false,
        "can_lifter_current_height": 0.0,
        "can_lifter_range": 0.0,
        "current_temperature": 6553.5,
        "current_rel_humidity": 6553.5,
        "water_level": false,
        "critical_temperature": false,
        "temperature": 23.5,
        "bases_carriage": false,
        "circuit_engaged": 22,
        "table_steps_position": 7555,
        "autotest_cycles_number": 0,
        "table_cleaning_status": [],
        "panel_table_status": false,
        "photocells_status": 189,
        "can_available": false,
        "mixer_door_status": false,
        "slave_enable_mask": [
            9,
            10,
            11,
            12,
            13,
            14,
            15,
            16,
            17,
            18,
            19,
            20,
            21,
            22,
            23,
            24,
            44
        ],
        "jar_photocells_status": 0,
        "stop_formula": 0,
        "punct_cleaning_proc": false,
        "punct_recirc_proc": false,
        "punctual_stirr_proc": false,
        "refill_proc": false,
        "dispensing_proc": false,
        "fuses_test": false,
        "autorecovery_component": 0,
        "crc_program_value": 37413,
        "autorecovery_proc": false,
        "machine_operation_proc": false,
        "pos_proc": false,
        "self_rec_proc": false,
        "crx_outputs_status": 0,
        "application_protocol_version": 16,
        "application_fw_version": "07.02.22",
        "boot_protocol_version": 0,
        "boot_fw_version": "02.01.00",
        "brush_rotation_duration": 0,
        "brush_rotation_counter": 0,
        "test_table_belt": 0,
        "test_pump_lost_steps": 0,
        "test_wear_table_pinion": 0,
        "test_roller_duration": 0,
        "test_valve_hardness": 0,
        "test_lift_operation": 0,
        "table_belt_test_result": 255,
        "pump_test_result": 255,
        "table_pinion_test_result": 255,
        "roller_test_result": 255,
        "brush_test_result": 255,
        "valve_hardness_test_result": 255,
        "lift_test_result": 255,
        "table_effort_test_result": 255,
        "machine_outputs_status": 8,
        "autorecovery_table_belt": 0,
        "autorecovery_pump": 0,
        "autorecovery_table_pinion": 0,
        "autorecovery_roller": 0,
        "autorecovery_brush": 0,
        "autorecovery_valve_hardness": 0,
        "autorecovery_lift": 0,
        "autorecovery_table_effort": 0,
        "autorecovery_error_code": 0,
        "currently_dispensed_1_8": 0,
        "currently_dispensed_9_16": 0,
        "error_message": "NO_ALARM",
        "timestamp": 1741343195.019
    }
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

