# comunicationHandler

Program comunicationHandler omogoča spremljanje in pošiljanje sporočil preko Kafka strežnika. Uporablja knjižnico confluent-kafka-python za komunikacijo z Kafka brokerji.

### Konstruktor

Konstruktor ```__init__``` sprejme naslednje parametre:
- ```server_address```: Naslov Kafka strežnika.
- ```consumer_group_name```: Ime skupine consumerjev

V konstruktorju se ustvarijo:
- ```AdminClient``` za kreiranje novih topicov.
- ```Consumer``` za sprejemanje sporočil.
- ```Producer``` za pošiljanje sporočil.

V primeru napake pri povezovanju z AdminClient, Consumer ali Producer, se sproži izjema z ustreznim opisom napake.

```python
  def __init__(self, server_address, consumer_group_name):
        self.server_address = server_address
        self.consumer_group_name = consumer_group_name

        try:
            self.admin_client = AdminClient({'bootstrap.servers': self.server_address})
        except error.KafkaError as e:
            raise(f"An error occured while the AdminClient tried to connect to Kafka. Error: {str(e)}")

        try:
            self.consumer = Consumer({
                'bootstrap.servers': server_address,
                'group.id': consumer_group_name,
                'auto.offset.reset': 'earliest'
            })
        except error.KafkaError as e:
            raise(f"An error occured while the Consumer tried to connect to Kafka. Error: {str(e)}")

        try:
            self.producer = Producer({'bootstrap.servers': server_address})
        except error.KafkaError as e:
            raise(f"An error occured while the Producer tried to connect to Kafka. Error: {str(e)}")
```

### create_topic

Funkcija sprejme ime novega topica, število particij in replikacijski faktor ter nato ustvari nov topic z danimi parametri.

Parametri:
- ```topic_name```: Ime topica.
- ```num_partitions```: Število particij za topic.
- ```replication_factor```: Replikacijski faktor za topic.

Sproži izjemo, če ustvarjanje topica ne uspe.

```python
def create_topic(self, topic_name, num_partitions, replication_factor):
    topic_conf = NewTopic(topic_name, num_partitions, replication_factor)
    futures = self.admin_client.create_topics([topic_conf])

    for future in futures:
        try:
            future.result()
            print(f"Topic {future.topic} created with replication factor {future.replication_factor}")
        except Exception as e:
            raise(f"Failed to create topic {future.topic}: {e}")
```

### delivery_report
Callback funkcija za poročila o dostavi sporočil. Izpiše status dostave sporočila.

Parametri:
- ```err```: Napaka, če dostava ni uspela.
- ```msg```: Objekt sporočila.

```python
def __delivery_report(err, msg):
    if err is not None:
        print('Message delivery failed: {}'.format(err))
```

### set_consumer_topic_subscribtion
Funkcija subscriba consumerja na določen topic. Opcijsko lahko ustvari topic, če ta ne obstaja.

Parametri:
- ```topic```: Ime topica.
- ```auto_topic_creation```: Boolean, ki določa, ali se topic avtomatsko ustvari, če ne obstaja (privzeto True).
- ```num_partitions```: Število particij za topic (privzeto 1).
- ```replication_factor```: Replikacijski faktor za topic (privzeto 1).

Sproži izjemo, če pride do napake med subscribanjem ali ustvarjanjem topica.

```python
def set_consumer_topic_subscribtion(self, topic, auto_topic_creation=True, num_partitions=1, replication_factor=1):
    try:
        self.consumer.subscribe([topic])
    except error.KafkaException as e:
        if 'Unknown topic or partition' in str(e):
            if auto_topic_creation:
                self.create_topic(topic, num_partitions, replication_factor)
                self.consumer.subscribe([topic])
            else:
                raise(f"Topic {topic} does not exist. auto_topic_creation set to false.")
        else:
            raise(f"An error occures. Error: {str(e)}")
```

### produce
Funkcija pošlje sporočilo na določen Kafka topic.

Parametri:
- ```topic```: Ime topica.
- ```message```: Sporočilo za pošiljanje.

Sproži izjemo, če pride do napake pri pošiljanju sporočila.

```python
def produce(self, topic, massage):
    try:
        self.producer.produce(topic, value=massage, callback=self.__delivery_report)    
    except error.KafkaError as e:
        print(f"Kafka error occured: {str(e)}")
```

### consume
Funkcija sprejme sporočila iz Kafka topica.

Parametri:
- ```timeout_len```: Dolžina timeouta v sekundah za operacijo poll (privzeto 1.0).

Vrne:
- Porabljeno sporočilo ali ```None```, če pride do timeouta.

Sproži izjemo, če pride do napake pri sprejemanju sporočila.

```python
def consume(self, timeout_len=1.0):
    consumer_msg = None
    try:
        consumer_msg = self.consumer.poll(timeout_len)
        if consumer_msg is None:
            print(f"Timeout reached. Timeout was set to {timeout_len} seconds.")
        else:
            return consumer_msg
    except error.KafkaError as e:
        raise(f"Kafka error occured: {str(e)}")
```

### end_handler
Funkcija zapre consumerja.

```python
def end_handler(self):
    self.consume.close()
```

# Vzpostavitev okolja

Vzpostavitev okolja za ta program vključuje namestitev potrebnih odvisnosti, konfiguracijo Kafka strežnika in pripravo Python okolja za izvajanje kode. V tej dokumentaciji bomo za vzpostavitev strežnika uporabili Docker in Confluent Kafka.

### 1. Vzpostavitev Kafka strežnika
Za vzpostavitev Kafka strežnika uporabimo Docker in Docker Compose z uporabo Confluent Kafka.

##### 1. Namestitev Dockerja
- Prenesite in namestite Docker iz [Docker spletne strani](). Prepričajte se, da imate nameščeno WSL 2 različico, če uporabljate Windows.

##### 2. Ustvarite docker-compose.yaml datoteko
- V svojem projektu ustvarite datoteko z imenom docker-compose.yaml in vanjo prilepite naslednjo vsebino. Priredite IP naslove po lastni meri, če je potrebno.

```yaml
version: '2.1'
services:
  zookeeper:
    image: confluentinc/cp-zookeeper:latest
    environment:
      ZOOKEEPER_CLIENT_PORT: 2181
      ZOOKEEPER_TICK_TIME: 2000
    ports:
      - "2181:2181"

  kafka:
    image: confluentinc/cp-kafka:latest
    depends_on:
      - zookeeper
    ports:
      - "9092:9092"
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1

  schema-registry:
    image: confluentinc/cp-schema-registry:latest
    depends_on:
      - kafka
    ports:
      - "8081:8081"
    environment:
      SCHEMA_REGISTRY_KAFKASTORE_BOOTSTRAP_SERVERS: PLAINTEXT://kafka:9092
      SCHEMA_REGISTRY_HOST_NAME: schema-registry
      SCHEMA_REGISTRY_LISTENERS: http://0.0.0.0:8081

```

##### 3. Zaženite Docker Compose
- Odprite CMD ali terminal v direktoriju, kjer se nahaja docker-compose.yaml, in zaženite naslednji ukaz ```docker-compose up```
- S tem ukazom boste vzpostavili Kafka strežnik in Zookeeper

### 2. Namestitev potrebnih Python modulov
Za uporabo comunicationHandler potrebujete Python knjižnico confluent_kafka. Priporočamo uporabo virtualnega okolja za upravljanje odvisnosti.

##### 1. Ustvarite in aktivirajte virtualno okolje:
- ```python -m venv venv``` 
- ```venv\Scripts\activate```

##### 2. Namestite confluent_kafka
- Ko je virtualno okolje aktivirano, namestite potrebno knjižnico z ukazom ```pip install confluent-kafka```

### 3. Konfiguracija in zagon aplikacije
Sedaj, ko imate pripravljen Kafka strežnik in Python okolje, lahko nastavite in zaženete vašo aplikacijo.

## Primer upotabe 
Tukaj je primer uporabe modula comunicationHandler.
```python
from comunication_handler import comunicationHandler

# Inicializacija handlerja
handler = comunicationHandler("localhost:9092", "my_consumer_group")

# Kreiranje topica
handler.create_topic("my_topic", 3, 1)

# Subscribanje na topic
handler.set_consumer_topic_subscribtion("my_topic")

# Pošiljanje sporočila
handler.produce("my_topic", "Hello Kafka!")

# Sprejemanje sporočila
message = handler.consume()
if message is not None:
    print(f"Received message: {message.value().decode('utf-8')}")

# Zapiranje handlerja
handler.end_handler()
```