# 📦 Kafka Microservices Example

Bu proje, Apache Kafka kullanarak mikroservisler arasında **event-driven (olay tabanlı)** iletişimi öğrenmek ve uygulamak amacıyla geliştirilmiştir.

## 🚀 Proje Amacı

Bu repo’nun amacı:

- Mikroservis mimarisini kavramak  
- Servisler arası **asenkron iletişim** kurmak  
- Apache Kafka’nın **producer / consumer** mantığını öğrenmek  
- Kafka’yı **Docker** ile hızlıca ayağa kaldırmak  

---

## 🧱 Mimari Yapı

Proje, birbirinden bağımsız çalışan mikroservislerden oluşur.  
Servisler doğrudan birbirleriyle konuşmaz; iletişim **Kafka topic’leri** üzerinden sağlanır.

Kafka-Microservices
│
├── docker-compose.yml
├── services
│ ├── order-service
│ ├── payment-service
│ ├── product-service
│ └── analytic-service


---

## 🛠️ Kullanılan Teknolojiler

- **Node.js**
- **Apache Kafka**
- **KafkaJS**
- **Docker & Docker Compose**
- **REST API**
- **Microservices Architecture**

---

## 🐳 Kafka Kurulumu (Docker)

Kafka ve Zookeeper, `docker-compose.yml` ile çalıştırılır.

### Kafka’yı başlatmak için:

```bash
docker compose up -d
Kafka çalışıyor mu kontrol etmek için:

docker ps
▶️ Servisleri Çalıştırma
Her servis kendi klasörü içinde ayrı ayrı çalıştırılır.

cd services/<service-name>
npm install
npm start
Örnek:

cd services/order-service
npm install
npm start
📡 Kafka Topics
Projede kullanılan örnek Kafka topic’leri:

Topic Name	Açıklama
order-created	Yeni sipariş oluşturuldu
payment-done	Ödeme tamamlandı
🔄 Çalışma Mantığı
Order Service, yeni bir sipariş oluşturur

order-created topic’ine bir event gönderir

Payment Service bu eventi dinler

Ödeme işlemi tamamlanınca payment-done event’i üretilir

Diğer servisler bu eventi tüketir

Bu yapı sayesinde servisler loosely coupled çalışır.

⚠️ Notlar
Bu proje öğrenme amaçlıdır

Production ortamı için:

Error handling

Retry & idempotency

Security

Monitoring & logging
gibi ek geliştirmeler gereklidir

📚 Kaynak
🎥 YouTube: Learn Microservices and Kafka with an E-Commerce Example
Lama Dev

👩‍💻 Geliştirici
Esra Yılmaz
Software Developer



