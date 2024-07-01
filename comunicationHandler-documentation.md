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