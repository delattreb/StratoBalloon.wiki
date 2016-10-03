# Sensors

## DS18B20

DS18B20 sensor is a numeric sensor. It work on 1-wire bus.
![DS18B20](http://www.framboise314.fr/wp-content/uploads/2014/02/sonde_DS18B20_600px.jpg)

![DS18B20](http://i.stack.imgur.com/5EKzW.png)

### Configuration on Rasperry Pi

Add these lines into **/etc/modules** file

`    File : /etc/modules`
    `w1-gpio`
    `w1-therm`


## DHT11

DHT11 sensor 