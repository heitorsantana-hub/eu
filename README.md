#include <WiFi.h>
#include <HTTPClient.h>

// --- PASSO 1: ATUALIZE SUAS CREDENCIAIS WI-FI ---
const char* ssid = "NOME_DA_SUA_REDE";        // Substitua pelo nome da sua rede Wi-Fi
const char* password = "SUA_SENHA_DO_WIFI";   // Substitua pela sua senha

// --- PASSO 2: ATUALIZE O ENDEREÇO DO SEU ARQUIVO PHP CORRETO ---
// CORRIGIDO: O código agora aponta para 'sensor_logger.php', conforme sua estrutura de arquivos no FTP.
const char* serverUrl = "http://SEU_DOMINIO_INFINITIFREE.COM/sensor_logger.php"; // <--- ATUALIZE ESTA LINHA COM SEU DOMÍNIO REAL!

// Pinos do hardware
const int sampleWindow = 50;  
unsigned int sample;
const int PINO_LED = 15;
#define SENSOR_PIN 2

void setup() {
  Serial.begin(115200);
  pinMode(SENSOR_PIN, INPUT);
  pinMode(PINO_LED, OUTPUT);
  
  // Conecta ao Wi-Fi
  WiFi.begin(ssid, password);
  Serial.println("Conectando ao Wi-Fi...");
  while (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Conectando...");
  }
  Serial.println("Conectado ao Wi-Fi!");
  Serial.print("Endereço IP: ");
  Serial.println(WiFi.localIP());
}

void loop() {
  unsigned long startMillis = millis();
  float peakToPeak = 0;
  unsigned int signalMax = 0;
  unsigned int signalMin = 1024;
  
  // Leitura do sensor para determinar a amplitude (Peak-to-Peak)
  while (millis() - startMillis < sampleWindow) {
    sample = analogRead(SENSOR_PIN);
    if (sample < 1024) {
      if (sample > signalMax) {
        signalMax = sample;
      } else if (sample < signalMin) {
        signalMin = sample;
      }
    }
  }
  
  peakToPeak = signalMax - signalMin;
  
  // Mapeamento do valor Peak-to-Peak para dB (ajuste os valores conforme o seu sensor)
  // O mapeamento original: map(peakToPeak, 20, 900, 49.5, 90) é usado, mas pode precisar de calibração.
  int db = map(peakToPeak, 20, 900, 49.5, 90);
  
  Serial.print("Loudness: ");
  Serial.print(db);
  Serial.println("dB");

  // Envia os dados para o site
  if (WiFi.status() == WL_CONNECTED) {
    HTTPClient http;
    // O nome da variável de envio deve ser 'decibeis' para o PHP receber corretamente.
    String postData = "decibeis=" + String(db); 

    http.begin(serverUrl);
    http.addHeader("Content-Type", "application/x-www-form-urlencoded");
    int httpResponseCode = http.POST(postData);

    if (httpResponseCode > 0) {
      Serial.print("HTTP Response code: ");
      Serial.println(httpResponseCode);
      String payload = http.getString();
      Serial.println("Servidor respondeu: " + payload);
    } else {
      Serial.print("Erro ao enviar dados (Código de erro): ");
      Serial.println(httpResponseCode);
      Serial.println("Verifique se o seu 'serverUrl' está correto e se o arquivo PHP existe.");
    }
    http.end();
  }

  // Lógica do LED
  if (db <= 60) {
    digitalWrite(PINO_LED, LOW);
  } else if (db > 60) {
    digitalWrite(PINO_LED, HIGH);
  }
  
  // Adicione um delay para evitar o envio de dados muito rápido (5 segundos)
  delay(5000);
}
