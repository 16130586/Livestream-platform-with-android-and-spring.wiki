# Node Broker (NB)

- Node broker receives message from Kafka (consumer-producer model)
- It also a socket io host, receives connections from android client
- When NB get a message from Kafka, it will look at the event of the message and do the suitable work
- There are there events:

    - onCreate
    - onReply
    - onDelete

# onCreate

![alt text](./data/img/node_broker/onCreate.png)

- NB creates a process with an owner id to receive and handle the message that sent to that id
- The process has a count down function, it will kill itself and send a notify to NB if no REPLY event when the cooldown end

# onDelete

![alt text](./data/img/node_broker/onDelete.png)

- the NB send the delete event to worker
- the worker send the finish message back to NB then kill itself

# onReply

![alt text](./data/img/node_broker/onReply.png)

- When the event `onReply` recieved by the worker, the worker reset the cool down time
- The worker handle the data (format, check valid, etc..) then send it back to NB
- NB send it to socket client
- If the socket is disconnected, the NB send the topic `M_ERROR` to the Kafka
- If the cooldown is end, the worker will trigger the `onDestroy()`, kill itself then send a message back to NB

# onError

![alt text](./data/img/node_broker/onError.png)

- When socket client is dissconected some how, but the NB still receiving the message, the node send the reply into the topic `M_ERROR` to stop sending message to that socket client id 

# Dataformat (example, change latger)

## onCreate

```js
{
    topic: 'M_EVENT',
    data: {
        event: 'onCreate',
        event_id: 'id',
        onwer_id: 'o_id',
        date: '1/1/1 6pm'
    }
}
```

## onDelete

```js
{
    topic: 'M_EVENT',
    data: {
        event: 'onDelete',
        event_id: 'id',
        onwer_id: 'o_id',
        date: '1/1/1 6pm'
    }
}
```

## onReply

```js
{
    topic: 'M_EVENT',
    data: {
        event: 'onDelete',
        event_id: 'id',
        onwer_id: 'o_id',
        date: '1/1/1 6pm'
        message: {
            .... will discusslater
        }
    }
}
```