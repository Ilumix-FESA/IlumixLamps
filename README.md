# IlumixLamps

```
#include <WiFi.h>
#include <PubSubClient.h>
#include <math.h>

const char* default_SSID = "DALOIA";
const char* default_PASSWORD = "Golfinho";
const char* default_BROKER_MQTT = "ec2-54-87-42-150.compute-1.amazonaws.com";
const int default_BROKER_PORT = 1883;
const char* default_TOPICO_SUBSCRIBE = "/TEF/69ff83b2772e1d3da6387c5e/cmd";
const char* default_TOPICO_PUBLISH_1 = "/TEF/69ff83b2772e1d3da6387c5e/attrs";
const char* default_TOPICO_PUBLISH_2 = "/TEF/69ff83b2772e1d3da6387c5e/attrs/l";
const char* default_ID_MQTT = "fiware_69ff83b2772e1d3da6387c5e";

const int PIN_R  = 21;
const int PIN_G  = 19;
const int PIN_B  = 18;
const int PIN_IR = 35;

const char* topicPrefix = "69ff83b2772e1d3da6387c5e";

char* SSID            = const_cast<char*>(default_SSID);
char* PASSWORD        = const_cast<char*>(default_PASSWORD);
char* BROKER_MQTT     = const_cast<char*>(default_BROKER_MQTT);
int   BROKER_PORT     = default_BROKER_PORT;
char* TOPICO_SUBSCRIBE  = const_cast<char*>(default_TOPICO_SUBSCRIBE);
char* TOPICO_PUBLISH_1  = const_cast<char*>(default_TOPICO_PUBLISH_1);
char* TOPICO_PUBLISH_2  = const_cast<char*>(default_TOPICO_PUBLISH_2);
char* ID_MQTT           = const_cast<char*>(default_ID_MQTT);

WiFiClient   espClient;
PubSubClient MQTT(espClient);

char          EstadoSaida       = '0';
unsigned long lastMsgTime       = 0;
unsigned long lastDimTime       = 0;
int           lastIrState       = HIGH;
unsigned long lastIrTriggerTime = 0;
const unsigned long debounceDelay = 500;

int   currentR = 255;
int   currentG = 255;
int   currentB = 255;

float smoothedLuminosityRaw = 0;
int   currentLuminosity     = 0;
const float alpha           = 0.5;

bool autoDimmerEnabled = true;
int  minDim            = 0;
int  maxDim            = 100;
int  manualBrightness  = 100;

// ──────────────────────────────────────────────
void initSerial() { Serial.begin(115200); }

void initWiFi() {
    delay(10);
    Serial.println("------Conexao WI-FI------");
    Serial.print("Conectando-se na rede: ");
    Serial.println(SSID);
    reconectWiFi();
}

void initMQTT() {
    MQTT.setServer(BROKER_MQTT, BROKER_PORT);
    MQTT.setCallback(mqtt_callback);
}

void setup() {
    InitOutput();
    initSerial();
    initWiFi();
    initMQTT();
    delay(5000);
    MQTT.publish(TOPICO_PUBLISH_1, "s|off");
}

void loop() {
    VerificaConexoesWiFIEMQTT();
    MQTT.loop();

    unsigned long now = millis();

    checkIRSensor();

    if (now - lastDimTime > 50) {
        lastDimTime = now;
        readAndDimLED();
    }

    if (now - lastMsgTime > 5000) {
        lastMsgTime = now;
        EnviaEstadoOutputMQTT();
        publishDadosSensores();
    }
}

// ──────────────────────────────────────────────
void checkIRSensor() {
    int irState = digitalRead(PIN_IR);
    unsigned long now = millis();

    if (irState == LOW && lastIrState == HIGH && (now - lastIrTriggerTime > debounceDelay)) {
        lastIrTriggerTime = now;
        Serial.println("- Movimento no IR detectado!");

        if (EstadoSaida == '0') {
            EstadoSaida = '1';
            updateSmartLED();
            Serial.println("- Estado Alterado por IR: LIGAR");
        } else {
            EstadoSaida = '0';
            setcolor(0, 0, 0);
            Serial.println("- Estado Alterado por IR: DESLIGAR");
        }
        EnviaEstadoOutputMQTT();
    }
    lastIrState = irState;
}

void reconectWiFi() {
    if (WiFi.status() == WL_CONNECTED) return;
    WiFi.begin(SSID, PASSWORD);
    while (WiFi.status() != WL_CONNECTED) {
        delay(100);
        Serial.print(".");
    }
    Serial.println();
    Serial.println("Conectado com sucesso na rede ");
    Serial.println(SSID);
    Serial.print("IP obtido: ");
    Serial.println(WiFi.localIP());
    digitalWrite(PIN_R, LOW);
    digitalWrite(PIN_G, LOW);
    digitalWrite(PIN_B, LOW);
}

void setcolor(int r, int g, int b) {
    analogWrite(PIN_R, r);
    analogWrite(PIN_G, g);
    analogWrite(PIN_B, b);
}

// ──────────────────────────────────────────────
void mqtt_callback(char* topic, byte* payload, unsigned int length) {
    String msg;
    for (unsigned int i = 0; i < length; i++) msg += (char)payload[i];
    msg.trim();
    Serial.println("Mensagem recebida: " + msg);

    String onTopic         = String(topicPrefix) + "@on|";
    String offTopic        = String(topicPrefix) + "@off|";
    String colorTopic      = String(topicPrefix) + "@setcolor|";
    String autoDimmerTopic = String(topicPrefix) + "@autodimmer|";
    String brightnessTopic = String(topicPrefix) + "@setbrightness|";
    String colorTempTopic  = String(topicPrefix) + "@setcolortemperature|";

    String cmdexeTopic = "/TEF/" + String(topicPrefix) + "/cmdexe";

    if (msg.startsWith(onTopic)) {
        EstadoSaida = '1';
        updateSmartLED();
        MQTT.publish(cmdexeTopic.c_str(), (String(topicPrefix) + "@on|on").c_str());
        Serial.println("- Comando executado: LIGAR");
    }

    else if (msg.startsWith(offTopic)) {
        EstadoSaida = '0';
        setcolor(0, 0, 0);
        MQTT.publish(cmdexeTopic.c_str(), (String(topicPrefix) + "@off|off").c_str());
        Serial.println("- Comando executado: DESLIGAR");
    }

    else if (msg.startsWith(colorTopic)) {
        String value = msg.substring(colorTopic.length());
        value.trim();

        int r = value.substring(0, value.indexOf(',')).toInt();
        value = value.substring(value.indexOf(',') + 1);
        int g = value.substring(0, value.indexOf(',')).toInt();
        int b = value.substring(value.indexOf(',') + 1).toInt();

        currentR = r; currentG = g; currentB = b;
        if (EstadoSaida == '1') updateSmartLED();

        String colorValue = String(r) + "," + String(g) + "," + String(b);
        MQTT.publish(cmdexeTopic.c_str(), (String(topicPrefix) + "@setcolor|" + colorValue).c_str());
        delay(50);
        MQTT.publish(TOPICO_PUBLISH_1, ("c|" + colorValue).c_str());
        Serial.println("- Comando executado: COR → " + colorValue);
    }

    else if (msg.startsWith(brightnessTopic)) {
        String value = msg.substring(brightnessTopic.length());
        value.trim();
        manualBrightness = value.toInt();
        // NÃO desativa o autoDimmer — manualBrightness vira o teto máximo do dimmer

        if (EstadoSaida == '1') updateSmartLED();

        MQTT.publish(cmdexeTopic.c_str(), (String(topicPrefix) + "@setbrightness|" + value).c_str());
        MQTT.publish(TOPICO_PUBLISH_1, ("b|" + value).c_str());
        Serial.println("- Comando executado: BRILHO TETO → " + value + "%");
    }

    else if (msg.startsWith(colorTempTopic)) {
        String value = msg.substring(colorTempTopic.length());
        value.trim();
        int kelvin = value.toInt();

        float temp = kelvin / 100.0;
        int r, g, b;

        if (temp <= 66) {
            r = 255;
            g = constrain(99.4708025861  * log(temp) - 161.1195681661, 0, 255);
            b = (temp <= 19) ? 0 : constrain(138.5177312231 * log(temp - 10) - 305.0447927307, 0, 255);
        } else {
            r = constrain(329.698727446  * pow(temp - 60, -0.1332047592), 0, 255);
            g = constrain(288.1221695283 * pow(temp - 60, -0.0755148492), 0, 255);
            b = 255;
        }

        currentR = r; currentG = g; currentB = b;
        if (EstadoSaida == '1') updateSmartLED();

        MQTT.publish(cmdexeTopic.c_str(), (String(topicPrefix) + "@setcolortemperature|" + value).c_str());
        String colorValue = String(r) + "," + String(g) + "," + String(b);
        MQTT.publish(TOPICO_PUBLISH_1, ("c|" + colorValue).c_str());
        Serial.println("- Comando executado: TEMPERATURA → " + value + "K");
    }

    else if (msg.startsWith(autoDimmerTopic)) {
        String value = msg.substring(autoDimmerTopic.length());
        value.trim();

        if (value == "off") {
            autoDimmerEnabled = false;
            MQTT.publish(TOPICO_PUBLISH_1, "ad|off");
            Serial.println("- Comando executado: AutoDimmer DESATIVADO");
        } else if (value == "on") {
            autoDimmerEnabled = true;
            MQTT.publish(TOPICO_PUBLISH_1, "ad|on");
            Serial.println("- Comando executado: AutoDimmer ATIVADO");
        } else {
            int sep = value.indexOf(',');
            if (sep != -1) {
                minDim = value.substring(0, sep).toInt();
                maxDim = value.substring(sep + 1).toInt();
                autoDimmerEnabled = true;
                MQTT.publish(TOPICO_PUBLISH_1, "ad|on");
                MQTT.publish(TOPICO_PUBLISH_1, ("mind|" + String(minDim)).c_str());
                MQTT.publish(TOPICO_PUBLISH_1, ("maxd|" + String(maxDim)).c_str());
                Serial.println("- AutoDimmer BOUNDS → Min:" + String(minDim) + "% Max:" + String(maxDim) + "%");
            }
        }

        if (EstadoSaida == '1') updateSmartLED();
        MQTT.publish(cmdexeTopic.c_str(), (String(topicPrefix) + "@autodimmer|" + value).c_str());
    }
}

// ──────────────────────────────────────────────
void VerificaConexoesWiFIEMQTT() {
    if (!MQTT.connected()) reconnectMQTT();
    reconectWiFi();
}

void EnviaEstadoOutputMQTT() {
    MQTT.publish(TOPICO_PUBLISH_1, EstadoSaida == '1' ? "s|on" : "s|off");
}

void InitOutput() {
    pinMode(PIN_R,  OUTPUT);
    pinMode(PIN_G,  OUTPUT);
    pinMode(PIN_B,  OUTPUT);
    pinMode(PIN_IR, INPUT);
    digitalWrite(PIN_R, LOW);
    digitalWrite(PIN_G, LOW);
    digitalWrite(PIN_B, LOW);

    boolean toggle = false;
    for (int i = 0; i <= 10; i++) {
        toggle = !toggle;
        digitalWrite(PIN_R, toggle);
        digitalWrite(PIN_G, toggle);
        digitalWrite(PIN_B, toggle);
        delay(200);
    }
}

void reconnectMQTT() {
    while (!MQTT.connected()) {
        Serial.print("* Tentando conectar ao broker: ");
        Serial.println(BROKER_MQTT);
        if (MQTT.connect(ID_MQTT)) {
            Serial.println("Conectado ao broker MQTT!");
            MQTT.subscribe(TOPICO_SUBSCRIBE);
            // Sinaliza ao backend para restaurar o estado salvo no banco
            MQTT.publish(TOPICO_PUBLISH_1, "s|off");
        } else {
            Serial.println("Falha. Nova tentativa em 2s...");
            delay(2000);
        }
    }
}

void readAndDimLED() {
    const int potPin  = 34;
    int sensorValue   = analogRead(potPin);

    smoothedLuminosityRaw = (alpha * sensorValue) + ((1.0 - alpha) * smoothedLuminosityRaw);
    // Físico: LDR alta tensão = ambiente claro = reduz LED
    currentLuminosity = constrain(map((int)smoothedLuminosityRaw, 0, 4095, 0, 100), 0, 100);

    if (EstadoSaida == '1') updateSmartLED();
}

void updateSmartLED() {
    float dimFactor;

    if (!autoDimmerEnabled) {
        // AutoDimmer off → brilho fixo exato
        dimFactor = constrain(manualBrightness, 0, 100) / 100.0;
    } else {
        // AutoDimmer on → escala entre minDim% e manualBrightness%
        // manualBrightness é o teto: ambiente 0% = manualBrightness%, ambiente 100% = minDim%
        int effectiveMax = constrain(manualBrightness, minDim, 100);
        int mappedDim    = map(currentLuminosity, 0, 100, effectiveMax, minDim);
        dimFactor = constrain(mappedDim, 0, 100) / 100.0;
    }

    setcolor((int)(currentR * dimFactor),
             (int)(currentG * dimFactor),
             (int)(currentB * dimFactor));
}

void publishDadosSensores() {
    MQTT.publish(TOPICO_PUBLISH_2, String(currentLuminosity).c_str());

    int brilhoAtual;
    if (EstadoSaida == '0') {
        brilhoAtual = 0;
    } else if (autoDimmerEnabled) {
        int effectiveMax = constrain(manualBrightness, minDim, 100);
        brilhoAtual = constrain(map(currentLuminosity, 0, 100, effectiveMax, minDim), 0, 100);
    } else {
        brilhoAtual = constrain(manualBrightness, 0, 100);
    }

    MQTT.publish(TOPICO_PUBLISH_1, ("b|" + String(brilhoAtual)).c_str());
}

```
