### Basic_Serial
Very basic example of UART communication. Sming allows you to work in an Arduino-like style.

### Basic_Blink
Simple blink example. We use Timer instead of a loop because we want to allow WiFi communications to work in the background.

[![ESP8266 Blink example](images/small/Blink.JPG)](images/Blink.JPG)

### Basic_WiFi
WiFi network connection and scanning functionality. Software Access Point.

### Basic_ScannerI2C
Classic Arduino I2C scanner with adaptations for Sming framework.

### Humidity_DHT22
ESP8266 DHT22 sensor reader.

[![ESP8266 DHT22 sensor example](images/small/DHT22.JPG)](images/DHT22.JPG)

### Temperature_DS1820
ESP8266 DS1820/DS18B20 sensor reader.

[![ESP8266 DS1820 example](images/small/DS1820.JPG)](images/DS1820.JPG)

### LiquidCrystal_44780
ESP8266 LiquidCrystal screen I2C connection example.

[![ESP8266 LiquidCrystal 44780 example](images/small/LiquidCrystal.JPG)](images/LiquidCrystal.JPG)

### Pressure_BMP180
ESP8266 BMP180 sensor reader.

[![ESP8266 BMP180 example](images/small/BMP180.JPG)](images/BMP180.JPG)

### Compass_HMC5883L
ESP8266 HMC5883L sensor reader.

[![ESP8266 HMC5883L example](images/small/HMC5883L.JPG)](images/HMC5883L.JPG)

### HttpClient_ThingSpeak
Example of HttpClient and direct ESP8266 ThingSpeak data pushing.

[![ESP8266 ThingSpeak example](images/small/ThingSpeak.png)](images/ThingSpeak.png)

### HttpServer_Bootstrap
ESP8266 embedded web server.

At start ESP will download all requried files from remote server. All content, including JQuery and Bootstrap will be saved on device (and can work offline). Static files stored in GZIPed mode.

[![ESP8266 WEB Server code ](images/small/Esp8266WebServer.png)](images/Esp8266WebServer.png)

### Light_BH1750
ESP8266 BH1750 sensor reader.

[![ESP8266 BH1750 example](images/small/BH1750.JPG)](images/BH1750.JPG)

### ScreenOLED_SSD1306
Example of direct work with SSD1306 OLED screen on ESP8266.

Minimal requirements: **ESP-03**

[![ESP8266 SSD1306 OLED screen example](images/small/SSD1306.JPG)](images/SSD1306.JPG)

### ScreenTFT_ILI9163C
Example of direct work with ILI9163C 1.44" TFT screen on ESP8266.

Minimal requirements: **ESP-03**

[![ESP8266 ILI9163C TFT screen example](images/small/ILI9163C.JPG)](images/ILI9163C.JPG)

### MeteoControl
More complex example of Internet of Things device. Can read humidity and temperature data from sensor and output it to screen with actual time. Time loaded directly from Google. Also with device can automatically control any external load.

**Features:**
* temperature
* humidity
* actual time from internet
* build-in display
* web control interface
* automatically control external load
* HTTP API for data reading & writing
* initialization from internet at first run

[![ESP8266 MeteoControl IoT Device](images/small/MeteoControl_IoT_device_1.JPG)](images/MeteoControl_IoT_device_1.JPG)
[![ESP8266 MeteoControl IoT Device](images/small/MeteoControl_IoT_device_3.JPG)](images/MeteoControl_IoT_device_3.JPG)

[![ESP8266 MeteoControl IoT Device](images/small/MeteoControl_IoT_device_2.JPG)](images/MeteoControl_IoT_device_2.JPG)
[![ESP8266 MeteoControl IoT Device](images/small/MeteoControl_IoT_device_4.JPG)](images/MeteoControl_IoT_device_4.JPG)

**How web interface looks like:**

[![ESP8266 web server interface](images/small/MeteoControl_IoT_device_config.png)](images/MeteoControl_IoT_device_config.png)