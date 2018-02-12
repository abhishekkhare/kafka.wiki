1. brew install mosquitto
2. Start the MQTT Broker with the default configuration `/usr/local/sbin/mosquitto`
3. Consumer: `mosquitto_sub -h 127.0.0.1 -t iot_data`
4. Producer:  `mosquitto_pub -h 127.0.0.1 -t iot_data -m "Hello world"`
5. ps -ef | grep mosquitto
6. killall mosquitto
