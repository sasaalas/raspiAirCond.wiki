# raspiAircond

raspiAirCond is collection of software components which allows user to control servos via ethernet connection. In this project servo controls aircondition unit airflow speed by manually turning speed knob. Tested with Raspbian Stretch (Python 3.5.3) and with Raspbian Buster (Python 3.7.3)

Servo attached to fan-speed knob. There is another slot waiting for servo to control thermostat:
![](https://github.com/sasaalas/raspiAirCond/blob/master/design/aircondUnitAndServo.png)

### Connecting servo to Raspberry PI
**TODO**: add description about servo interface and how to wire servos.
![](https://github.com/sasaalas/raspiAirCond/blob/master/design/raspiServoConnection.png)

## Use case 1: using MQTT connection
Preconditions:
* There is MQTT -broker available. In this example RabbitMQ with MQTT -plugin is running at 192.168.0.2/1883. MQTT -username and -password must be set in mqttHomeListener.py.
* I2C is enabled. This can be done using Raspberry Pi Configuration -utility.

![](https://github.com/sasaalas/raspiAirCond/blob/master/design/Infrastructure.png)

Home Assistant UI looks something like this:
![](https://github.com/sasaalas/raspiAirCond/blob/master/design/homeAssistant.png)

Running mqttHomeListener 
* cd mqttListener
* pip3 install smbus2 paho-mqtt
* python3 mqttHomeListener.py --brokerUrl 192.168.0.2 --brokerPort 1883

## Use case 2: using REST -api
Preconditions:
* NodeJS x.x.x
* NPM y.y.y

![](https://github.com/sasaalas/raspiAirCond/blob/master/design/InfrastructureREST.png)

Running restAPI
* cd restAPI
* npm install 
* node bin/www


