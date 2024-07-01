# consumer

Program inicializira različne števce in merilnike Prometheus za nadzorovanje prometa in podatkov, ki jih pošilja odjemalec. Prometheus strežnik je vzpostavljen na portu 8000. Nalagata se modela YOLOv8 in Keras (DenseNet121) za lokalizacijo in prepoznavo prometnih znakov. Inicializira se indeks razredov, ki vsebuje imena vseh znakov, ki se prepoznavajo. Ustvari se komunikacijski vmesnik (comunicationHandler) na IP naslovu strežnika in vratih 9092, ki se naroči na ustrezen topic za sprejemanje sporočil od odjemalca.

## Inicializacija
Ustvarijo se različni števci in merilniki Prometheus:
- ```SIGN_COUNT```: Število prepoznanih in klasificiranih znakov z modelom DenseNet121.
- ```ALL_SIGN_COUNT```: Število vseh zaznanih znakov z modelom YOLOv8.
- ```HEATMAP_POINTS```: Točke v 2D prostoru, ki predstavljajo heatmapo.
- ```POINTS_ALL```: Točke v 2D prostoru, ki predstavljajo vse znake.
- ```MOBILE_REQUESTS```: Število prejetih zahtev od mobilnega odjemalca.
- ```CLASS_COUNT```: Število pojavitev vsakega posameznega znaka.

```python
SIGN_COUNT = Counter('signs_detected', 'Number of signs detected and classifyed by the DenseNet121 model')
ALL_SIGN_COUNT = Counter('all_signs_detected', 'Number of signs detected by the YOLOv8 model')
HEATMAP_POINTS = Gauge('heatmap_points', 'points in 2D space that represent the heatmap', ['x', 'y'])
POINTS_ALL = Gauge('points_all', 'points in 2D space that represent all signs', ['x', 'y'])
MOBILE_REQUESTS = Counter('mobile_requests', 'Number of reciaved requests from the mobile client')
CLASS_COUNT = Counter('sign_occurrences', 'Number of occurrences of each sign', ['class'])
```

Prometheus se poveže na vrata 8000

```python
start_http_server(8000)
```

Naložita se modela:
- TensorFlow Keras model (TSC_final_DN121.h5).
- YOLO model (best.pt).

```python
model_tf = tf.keras.models.load_model(r'models\TSC_final_DN121.h5')
model_yolo = YOLO('models/best.pt')
```

Inicializira se class_index, ki preslika indekse v imena razredov znakov.
```python
model_tf = tf.keras.models.load_model(r'models\TSC_final_DN121.h5')
model_yolo = YOLO('models/best.pt')
```

Inicializira se class_index, ki preslika indekse v imena razredov znakov.
```python
class_index = {'10': 0, '100': 1, '120': 2, '20': 3, '30': 4, '30-': 5, '40': 6, '40-': 7, '50': 8, '50-': 9, '60': 10, '60-': 11, '70': 12, '70-': 13, '80': 14, '80-': 15, 'delo_na_cestiscu': 16, 'kolesarji_na_cestiscu': 17, 'konec_omejitev': 18, 'odvzem_prednosti': 19, 'otroci_na_cestiscu': 20, 'prednost': 21, 'prehod_za_pesce': 22, 'stop': 23, 'unknown': 24}
```

## Komunikacija in Obdelava Sporočil
Ustvari se comunicationHandler na IP naslovu 10.8.2.2:9092 in se naroči na topic test-pictures-flutter.
```python
ip = '10.8.2.2:9092'

handle = comunicationHandler(ip, 'server_group')
handle.set_consumer_topic_subscribtion('test-pictures-flutter', False)
```

V zanki while se preverja, ali je prispelo novo sporočilo:
- Če sporočilo ni prazno, se obdeluje naprej.
- Sporočilo se dekodira iz JSON formata v Python slovar.
- Poveča se števec MOBILE_REQUESTS za ena.
- Pripravi se nov slovar z trenutnim časom in praznim seznamom za rezultate.

```python
while True:
    msg = handle.consume(1.0)

    if msg is not None:
        try:
            decoded_payload = json.loads(msg.value().decode('utf-8'))
        except json.JSONDecodeError:
            print("Failed to decode JSON message.")
            continue

        MOBILE_REQUESTS.inc(1)
        index += 1

        packet = {
            "Result" : [],
            "DateTime" : str(datetime.fromtimestamp(time(), tz=timezone.utc))
        }
```

## Obdelava Slike
Slika iz prejetega sporočila se pretvori v numpy array in se shrani kot PNG datoteka za namen beleženja.

```python
image_bytes = np.array(decoded_payload.get("Image"), dtype=np.uint8).tobytes()
image_bytes = Image.open(BytesIO(image_bytes))
image_bytes = np.array(image_bytes)
        
Image.fromarray(image_bytes).save(f"img/{index}.png")
```

Slika se poda YOLOv8 modelu za lokalizacijo prometnih znakov.

```python
 results = model_yolo(image_bytes)[0]
```

## Lokalizacija in Prepoznava
- Za vsak zaznan znak se poveča števec ALL_SIGN_COUNT za ena.
```python
ALL_SIGN_COUNT.inc(1)
```
- Iz slike se izreže del, kjer je zaznan znak, spremeni se velikost na 224x224 in pripravi se za Keras model.
```python
x1, y1, x2, y2 = cutout
x1, y1, x2, y2 = int(x1), int(y1), int(x2), int(y2)
```

Model napove razred znaka in njegovo zanesljivost.
- Če je znak prepoznan kot unknown ali zanesljivost ni zadostna (manj kot CONFIDENCE_THRESHOLD), se znak preskoči.
- Če je znak prepoznan in zanesljivost zadostuje, se poveča števec za vrsto znaka, posodobijo se pozicije znakov na Prometheusu in številka znaka se doda rezultatom.

```python
for result in results:
    for conf, cutout, centre in zip(result.boxes.conf, result.boxes.xyxy, result.boxes.xywh):
        ALL_SIGN_COUNT.inc(1)
        x, y, _, _ = centre
        x1, y1, x2, y2 = cutout
        x1, y1, x2, y2 = int(x1), int(y1), int(x2), int(y2)
        sign_image = image_bytes[y1:y2, x1:x2]
        sign_image = Image.fromarray(sign_image).resize((224, 224), Image.LANCZOS)
        sign_image = np.array(sign_image)
        sign_image = sign_image / 255.0
        sign_image = np.expand_dims(sign_image, axis=0)

        prediction_vec = model_tf(sign_image)
        predicted_class_index = np.argmax(prediction_vec)
        predicted_confidence = prediction_vec[0][predicted_class_index]

        if predicted_class_index == 24:
            continue

        if predicted_confidence >= CONFIDENCE_THRESHOLD:
            CLASS_COUNT.labels(class_index[predicted_class_index]).inc()
            POINTS_ALL.labels(x=int(x), y=int(y)).set(1)
            packet["Result"].append(str(predicted_class_index))
            print(class_index[predicted_class_index])
            sign_positions = np.append(sign_positions, [[x1, y1]], axis = 0)
            sign_positions = np.append(sign_positions, [[x2, y2]], axis = 0)
```

## Posodobitev Heatmape in Pošiljanje Rezultatov

- Če so bile zaznane pozicije znakov, se posodobi heatmapa z algoritmom Graham-Hull.
- Posodobijo se točke na Prometheusu.
- Poveča se števec SIGN_COUNT glede na število prepoznanih znakov.
- Seznam rezultatov se pretvori v niz in se skupaj z ostalimi podatki pošlje nazaj odjemalcu.

```python
if len(sign_positions) > 0:
    sign_positions = grahm_algorithm(np.array(sign_positions))
    print(sign_positions)
    for x, y in sign_positions:
        HEATMAP_POINTS.labels(x=x, y=y).set(1)

SIGN_COUNT.inc(len(packet["Result"]))

packet["Result"] = ','.join(packet["Result"])
pred = json.dumps(packet)
handle.produce(decoded_payload.get("IP"), pred.encode('utf-8'))
```

# Vzpostavitev okolja

Vzpostavitev okolja za uporabo consumerja vključuje namestitev potrebnih odvisnosti, konfiguracijo Kafka strežnika in pripravo Python okolja za izvajanje kode. V tej dokumentaciji bomo za vzpostavitev strežnika uporabili Docker.

## Vzpostavitev Kafka strežnika
Za vzpostavitev Kafka strežnika uporabite Docker in Docker Compose.
V [docker-compose.yaml](todo) datoteki priredite ip naslove po lastni meri.

### Namestitev Dockerja

- Prenesite in namestite Docker iz Docker spletne strani. Prepričajte se, da imate nameščeno WSL 2 različico, če uporabljate Windows.

### Zaženite Docker Compose
- Odprite CMD ali terminal v direktoriju, kjer se nahaja [docker-compose.yaml](todo), in zaženite ukaz ```docker compose up```
- S tem ukazom boste vzpostavili Kafka strežnik in Zookeeper z Prometheus in Grafana.

## Namestitev potrebnih Python modulov

- [numpy](https://numpy.org)
- [Pillow](https://python-pillow.org)
- [io](https://docs.python.org/3/library/io.html)
- [time](https://docs.python.org/3/library/time.html)
- [ultralytics](https://pypi.org/project/ultralytics/)
- [prometheus_client](https://pypi.org/project/prometheus-client/)
- [tensorflow 2](https://www.tensorflow.org/tutorials/quickstart/beginner)
- [datetime](https://docs.python.org/3/library/datetime.html)
- [numba](https://numba.pydata.org)
- [sys](https://docs.python.org/3/library/sys.html)
- [confluent kafka](https://docs.confluent.io/platform/current/clients/confluent-kafka-python/html/index.html)

Vse potrebne knjižnice lahko namestite z ukazom:
- ```pip install numpy pillow confluent-kafka ultralytics prometheus-client tensorflow```

## Zagon programa
- Sedaj, ko imate pripravljen Kafka strežnik in Python okolje, lahko nastavite in zaženete vašo aplikacijo.
- Prepričajte se, da so naslovi Kafka strežnika, poti do modelov in drugi parametri pravilno nastavljeni v aplikaciji.
- Po vzpostavitvi Kafka strežnika in pripravi okolja lahko aplikacijo zaženete.