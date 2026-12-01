# Sensori (Bento)

[Bento](https://warpstreamlabs.github.io/bento/) legge il [BME280](../hardware/bme280.md) e il [PMS5003](../hardware/pms5003.md), calcola la mediana delle letture e le pubblica su MQTT con la configurazione per Home Assistant.

Un solo container legge entrambi i sensori: il BME280 tramite i file esposti dal driver del kernel, il PMS5003 dalla porta seriale. Ogni minuto calcola la mediana di circa 60 letture (una al secondo) e pubblica i valori, che il broker trattiene (`retained`), così Home Assistant li ritrova anche dopo un riavvio.

Servono i sensori già collegati e verificati (vedi [BME280](../hardware/bme280.md) e [PMS5003](../hardware/pms5003.md)), il broker [MQTT](mqtt.md) attivo e Podman con lingering ([Requisiti](../requisiti.md)). L'utente deve inoltre appartenere al gruppo `dialout` per leggere la seriale:

```bash
groups
sudo usermod -aG dialout "$USER"
```

Il secondo comando serve solo se `dialout` non compare nell'elenco e richiede un nuovo login per avere effetto.

## Configurazione

I file di questa pagina sono nella cartella `bento/` del repository: quelli di configurazione vanno copiati in `~/Code/bento/`, mentre `bento.container` va in `~/.config/containers/systemd/`.

```bash
mkdir -p ~/Code/bento/resources ~/Code/bento/sensors/bme280 ~/Code/bento/sensors/pms5003
```

### Configurazione principale

`~/Code/bento/bento.yaml`:

```yaml
{{#include ../../bento/bento.yaml}}
```

L'API HTTP è disattivata: non serve e non vogliamo esporre una porta in più.

### Mediana

`~/Code/bento/resources/aggregation.yaml`:

```yaml
{{#include ../../bento/resources/aggregation.yaml}}
```

`archive` raccoglie il batch di 60 messaggi in un unico array JSON. La mappa `median` ordina i valori e prende quello centrale, oppure la media dei due centrali se il numero di campioni è pari. L'ultima riga applica `median` a ogni campo dei campioni.

### Uscita MQTT

`~/Code/bento/resources/mqtt.yaml`:

```yaml
{{#include ../../bento/resources/mqtt.yaml}}
```

Il topic viene preso dai metadati del messaggio, impostati da ogni sensore.

### BME280

Il driver del kernel espone il BME280 come dispositivo IIO, con unità proprie: `in_temp_input` in millesimi di °C, `in_pressure_input` in kPa e `in_humidityrelative_input` in millesimi di percento.

`~/Code/bento/sensors/bme280/read.blobl`:

```coffee
{{#include ../../bento/sensors/bme280/read.blobl}}
```

Le divisioni convertono le unità e arrotondano a due decimali. Il secondo argomento `true` di `file` disabilita la cache: i file cambiano a ogni lettura, quindi vanno riletti ogni volta.

`~/Code/bento/sensors/bme280/bme280.yaml`:

```yaml
{{#include ../../bento/sensors/bme280/bme280.yaml}}
```

`generate` produce un campione al secondo; `batched` li raccoglie per 60 secondi e applica la mediana. Se una lettura fallisce, il `catch` la scarta.

`~/Code/bento/sensors/bme280/discovery.blobl`:

```coffee
{{#include ../../bento/sensors/bme280/discovery.blobl}}
```

Per ogni campo vengono pubblicati un messaggio di discovery per Home Assistant (sul topic `homeassistant/sensor/.../config`) e uno con il valore.

### PMS5003

Il decoder si aspetta i 28 byte che seguono l'intestazione `BM\x00\x1c` (i due byte `0x42 0x4D` e la lunghezza `0x001C`): 26 byte di dati e 2 di checksum. Il checksum è la somma dei 30 byte del frame senza i due byte finali, cioè `0x42 + 0x4D + 0x00 + 0x1C + somma dei dati`, ovvero `171 + somma dei dati`.

`~/Code/bento/sensors/pms5003/pms5003.yaml`:

```yaml
{{#include ../../bento/sensors/pms5003/pms5003.yaml}}
```

`custom_delimiter` divide il flusso sulla sequenza di intestazione, così ogni messaggio contiene un frame. I frame incompleti o corrotti vengono scartati dal controllo di lunghezza e di checksum.

`~/Code/bento/sensors/pms5003/decode.blobl`:

```coffee
{{#include ../../bento/sensors/pms5003/decode.blobl}}
```

I 26 byte di dati sono 13 valori a 16 bit big-endian; gli ultimi due byte (il tredicesimo valore) sono riservati e non vengono pubblicati.

`~/Code/bento/sensors/pms5003/discovery.blobl`:

```coffee
{{#include ../../bento/sensors/pms5003/discovery.blobl}}
```

Le letture "industrial" (`_cf1`) sono disabilitate per impostazione predefinita in Home Assistant: sono pensate per ambienti industriali, mentre quelle atmosferiche sono più adatte all'aria domestica.

## Servizio

`~/.config/containers/systemd/bento.container`:

```ini
{{#include ../../bento/bento.container}}
```

- `HostName=%H` fa sì che `hostname()` dentro il container restituisca il nome del Raspberry, usato nei topic e negli identificativi di Home Assistant.
- `AddDevice` e `GroupAdd=keep-groups` servono per la seriale: il container eredita i gruppi dell'utente, quindi `dialout` deve essere tra questi.
- `Mount` espone in sola lettura la cartella IIO del BME280. Se il sensore è all'indirizzo `0x76` il percorso diventa `1-0076`.
- `ExecStartPre` configura la seriale: Bento legge il dispositivo come un file e non imposta i parametri della porta.
- `-r 'resources/*.yaml'` carica le risorse condivise, mentre `streams 'sensors/*/*.yaml'` avvia uno stream per ogni sensore.

## Attivazione e verifica

```bash
systemctl --user daemon-reload
systemctl --user enable --now bento.service
journalctl --user -u bento -n 30 --no-pager
```

Se `journalctl` non mostra errori, i dati dovrebbero essere su MQTT:

```bash
podman exec mosquitto mosquitto_sub -h 127.0.0.1 -t "$(hostname)/#" -v
```

Dovrebbero comparire i topic `$(hostname)/bme280/...` e `$(hostname)/pms5003/...`, oltre ai messaggi di discovery.

## Aggiornamenti

```bash
podman pull ghcr.io/warpstreamlabs/bento:1
systemctl --user restart bento.service
```
