# FlyverMQ
Flyver SDK provides message queue for interprocess communication. Through it every component can register itself as a producer or consumer for an arbitrary topic, and receive messages published to it.

# How to

# Producers
To register to the message queue as a producer, your component should subclass the abstract class FlyverMQProducer, and call the super() constructor with the topic, to which it wishes to publish messages

        public class MyProducer extends FlyverMQProducer {
            MyProducer() {
               super("mytopic");
        }

after that, it should register to the Message queue with the register(boolean replaceExisting) method, provided by the superclass.

New messages are added to the queue via the addMessage(FlyverMQMessage message) method, also provided by the superclass
## Callbacks
Producers have four callbacks
### registered()
This callback is called when the provider is successfully registered to the Message Queue
### unregistered() 
This callback is called when the provider is removed from the queue by any means
### onPause() 
Providers should implement pause functionallity to halt sending events to the queue on request.
This callback is called when a pause is requested for the current provider
### onResume() 
This callback is called to resume an already paused provider

# Consumers
Every class implementing the FlyverMQConsumer interface can register to a topic, and be notified for new messages received on it. 

    FlyverMQ.getInstance().registerConsumer(FlyverMQConsumer consumer, String topic)

## Callbacks
### onDataReceived(SimpleMQMessage message) 
This callback is called every time a new message is received on the topic, that the consumer is registered to.
### unregistered
This callback is called when the consumer is unregistered from the Message Queue