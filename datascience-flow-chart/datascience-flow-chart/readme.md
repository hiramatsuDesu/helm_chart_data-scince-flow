## Data Science Flow Lab

Este laboratorio demuestra la construcción de un flujo de datos de extremo a extremo sobre Kubernetes utilizando Helm, para construir un chart, el cuál utiliza los siguientes sub-charts Apache Kafka, Apache NiFi, TimescaleDB y un script de Python producer: hiramatsudesu/kafka-python-producer:v1.


El objetivo es simular un escenario típico de IoT/Data Science donde un productor genera datos continuamente, Kafka actúa como plataforma de mensajería, NiFi realiza el procesamiento del flujo y finalmente los datos son persistidos en una base de datos PostgreSQL/TimescaleDB.


Esta construído sobre minikube pero en producción puede variar un poco

## Arquitectura:

´´´
                 +----------------------------+
                 | Python Producer            |
                 | (Sensor Simulator)         |
                 +-------------+--------------+
                               |
                               |
                               v
                    Kafka Topic
                 data-science-flow
                               |
                               |
                               v
                    Apache NiFi 2.10
                 ConsumeKafkaRecord
                               |
                               v
                ScriptedTransformRecord
            (Groovy Timestamp Conversion)
                               |
                               v
                  PutDatabaseRecord
                               |
                               v
                     TimescaleDB

´´´

Diagrama de flujo de este helm chart
```mermaid
flowchart LR

    subgraph Helm["Helm Chart: data-science-flow"]
        direction LR

        subgraph Producer["Producer Subchart"]
            P[Python Producer<br/>hiramatsudesu/kafka-python-producer:v1]
        end

        subgraph Kafka["Kafka Subchart"]
            K[(Topic:<br/>data-science-flow)]
        end

        subgraph NiFi["NiFi Subchart"]
            C[ConsumeKafkaRecord]
            S[ScriptedTransformRecord<br/>Groovy]
            D[PutDatabaseRecord]

            C --> S
            S --> D
        end

        subgraph DB["TimescaleDB Subchart"]
            T[(TimescaleDB)]

            Table["Table: data<br/><br/>id BIGSERIAL<br/>uuid UUID<br/>received_at TIMESTAMPTZ"]
        end
    end

    P -- JSON cada 2 segundos --> K
    K --> C
    D --> T
    T --> Table
```

## Componentes
Este Helm Chart instala automáticamente los siguientes subcharts:

´´´
dependencies:
  - name: timescaledb
  - name: kafka
  - name: nifi
  - name: producer
´´´

Instalar mediante:  
´´´
helm install data-flow .  

kubectl get all
´´´

## nifi
image: apache/nifi:2.10.0  
NiFi consume los mensajes desde Kafka, realiza una transformación sobre el registro y almacena el resultado en la base de datos mediante PutDatabaseRecord.  

´´´
kubectl port-forward svc/nifi-service 8443:8443  

https://localhost:8443/nifi/  
´´´

- Ingresar usuario y clave configurados en values  

- Importar el flujo que está adjunto como data-flow.json


## kafka
Broker de mensajería imagen: apache/kafka:4.0.0 al cuál se conecta el script de python hiramatsudesu/kafka-python-producer:v1


# 1. Crear un tópico desde la consola
La imagen oficial de Apache Kafka (apache/kafka:4.0.0) almacena todos sus scripts binarios de administración dentro de la ruta /opt/kafka/bin/.

Para crear tu primer tópico, debes ejecutar el script kafka-topics.sh dentro del contenedor de la siguiente manera:

# Ejecuta este comando en tu terminal para enviar la orden directamente al Pod
kubectl exec -it kafka-official-0 -- /opt/kafka/bin/kafka-topics.sh \
  --bootstrap-server localhost:9092 \
  --create \
  --topic data-science-flow \
  --partitions 3 \
  --replication-factor 1


--partitions 3: Es una buena práctica crear los tópicos con más de una partición para que en el futuro puedas escalar el paralelismo.

--replication-factor 1: Como solo tenemos un nodo (un único Pod en nuestro StatefulSet), el factor de replicación obligatoriamente debe ser 1

## Python producer
El productor es una aplicación Python que simula un sensor industrial. Se conecta al tópico de kafka: data-science-flow y comienza a publicar los mensajes

Cada 2 segundos publica un mensaje JSON en Kafka.  

Ejemplo:  
```
{
  "timestamp": 1784580929,
  "metric_id": "sensor_9",
  "accuracy": 0.9878,
  "loss": 0.0359,
  "uuid": "e6386767-64ac-4569-93ff-63767458ba28"
}
```

