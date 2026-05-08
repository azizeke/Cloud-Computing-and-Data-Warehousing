# Cloud-Computing-and-Data-Warehousing


    VIDEO-1 AWS DE ISLEM VE DEPOLAMA 

	AWS'de iki ana kategori var: Compute (İşleme) ve Storage (Depolama). Sana her ikisini de gerçek hayat örnekleriyle anlatayım
	Compute (İşleme) — Kodunu nerede çalıştırırsın?
	EC2 → Kiralık sanal bilgisayar. Tam kontrol sende. Sunucuyu kendin yönetirsin. Örnek: web sitesi, API servisi çalıştırmak.
	Lambda → Serverless. "Sunucu yok, sadece fonksiyon var" diye düşün. Bir dosya S3'e yüklendiğinde otomatik tetiklenir. TASK 1'deki CSV doğrulama tam bu!
	ECS / EKS → Docker container'larını çalıştırmak için. ECS = AWS'nin kendi sistemi, EKS = Kubernetes ile çalışır.
	________________________________________
	Storage (Depolama) — Veriyi nerede tutarsın?
Servis	Ne gibi düşün	Ne zaman
S3	Google Drive gibi ama dev ölçekli	Her tür dosya, data lake
EBS	Harici hard disk	EC2'ye bağlı, sadece o VM kullanır
EFS	Ağ klasörü	Birden fazla sunucu aynı anda erişir
Glacier	Soğuk depo	Yıllık arşiv, çok ucuz ama yavaş


== >VIDEO2  AWS DE STORAGE, EBS, S3 VE EFS

EBS (Elastic Block Store) Bilgisayarına taktığın harici SSD gibi düşün. Sadece o bir bilgisayarda çalışır, başkası kullanamaz. EC2 silinirse EBS de gider (isteğe göre). Veritabanı dosyaları, işletim sistemi gibi şeyler burada durur.
________________________________________
S3 (Simple Storage Service) Google Drive veya Dropbox gibi ama çok daha büyük ve güçlü. Dosyayı bir kez yüklersin, dünyanın her yerinden, sonsuz sayıda kişi/sunucu erişebilir. TASK 1'de kullandığın raw/, validated/, gold/ klasörleri hep S3 bucket içinde. Lambda da S3'e dosya gelince tetikleniyor.
________________________________________
EFS (Elastic File System) Şirketin ortak ağ klasörü gibi. 10 sunucu aynı anda aynı dosyaya erişebilir. Örnek: 5 farklı EC2 sunucusu aynı log dosyasına aynı anda yazıyor.
________________________________________
En kolay hatırlama yöntemi:
Soru	Cevap
Kaç sunucu erişir?	EBS=1, EFS=çok, S3=herkese açık
Ne tür veri?	EBS=sistem, EFS=paylaşılan dosya, S3=her şey
Data engineering'de hangisi?	Genelde S3 kullanılır

VIDEO-3 GCP HESAPLAMA VE DEPOLAMA 
Compute (İşleme)
Compute Engine → AWS EC2'nin tam karşılığı. Sanal makine kiralarsın, üzerinde ne istersen çalıştırırsın. İsim farklı, iş aynı.
Cloud Functions → AWS Lambda'nın karşılığı. Serverless, yani sunucu yönetmeden sadece fonksiyon yazarsın. GCS'ye dosya gelince tetiklenebilir, tıpkı Lambda'nın S3'te yaptığı gibi.
GKE (Google Kubernetes Engine) → AWS EKS'nin karşılığı. Kubernetes container'larını yönetir. GKE aslında piyasada en olgun Kubernetes servisi olarak bilinir çünkü Kubernetes'i Google icat etti.
________________________________________
Storage (Depolama)
Cloud Storage (GCS) → AWS S3'ün karşılığı. Bucket yapısı, klasör mantığı, her şey neredeyse aynı. Data lake olarak kullanılır, BigQuery ile çok iyi entegre olur.
Persistent Disk → AWS EBS'nin karşılığı. VM'e bağlı sanal hard disk. Tek fark: GCP'de bir Persistent Disk birden fazla VM'e aynı anda bağlanabilir (EBS'de bu kısıtlıydı).
Filestore → AWS EFS'nin karşılığı. Birden fazla VM'in aynı anda eriştiği paylaşımlı klasör sistemi.
________________________________________
En önemli pratik bilgi: Data Engineering için GCP'de genellikle şu üçlü kullanılır: Cloud Storage (ham veri) → Dataflow (işleme) → BigQuery (analiz). Bu, AWS'deki S3 → Glue → Redshift ile birebir aynı mantık. 😊

VIDEO-4  CLOUD STORAGE 
Cloud Storage (GCS — Google Cloud Storage) AWS S3 ile neredeyse birebir aynı. Bucket oluşturursun, içine dosya atarsın. CSV, JSON, Parquet, resim, video — her şey gider. Data engineering'de "ham veri" buraya düşer. BigQuery ile çok iyi entegre olur, direkt GCS'deki dosyayı sorgulayabilirsin.
________________________________________
Cloud SQL "Klasik veritabanı ama Google yönetiyor" diye düşün. MySQL, PostgreSQL veya SQL Server kurarsın, yedekleme, güncelleme, güvenlik hepsini Google halleder. Bir e-ticaret sitesinin kullanıcı tablosu, sipariş tablosu gibi şeyler burada durur. AWS'deki RDS'in karşılığı.
________________________________________
Cloud Firestore NoSQL yani tablo yok, SQL yok. Bunun yerine JSON belgeler var. Örneğin bir kullanıcının profili şöyle saklanır: { isim: "Ali", yaş: 25, şehir: "İstanbul" }. Mobil ve web uygulamalarında çok kullanılır çünkü gerçek zamanlı güncelleme yapabilir. AWS DynamoDB'nin karşılığı.
________________________________________
BigQuery Buradaki en kritik servis bu. Data warehouse, yani analiz için tasarlanmış. Milyarlarca satırı saniyeler içinde sorgularsın. Normal bir veritabanına "100 milyon satırı analiz et" dersen çöker, BigQuery güler geçer. AWS Redshift'in karşılığı ama BigQuery serverless, yani sunucu kurman gerekmez, sadece SQL yazarsın.
________________________________________
Kafanda netleşmesi için karşılaştırma:
Servis	Ne gibi düşün	Kullanım yeri
GCS	Google Drive (dev ölçekli)	Ham dosya, data lake
Cloud SQL	Normal MySQL/PostgreSQL	Uygulama verisi
Firestore	Esnek JSON kutusu	Mobil/web uygulama
BigQuery	Dev analiz motoru	Raporlama, veri analizi

VIDEO-5 AWS’NIN ARM
ARN nedir ve neden lazım?
AWS'de milyonlarca kaynak var — S3 bucket'ları, Lambda fonksiyonları, IAM rolleri, EC2 makineleri... Bunları birbirinden ayırt etmek için her kaynağa benzersiz bir kimlik verilir. Bu kimliğe ARN denir. TC kimlik numarası gibi düşün — her kaynağın kendine ait tekil bir ARN'si var.
________________________________________
ARN'nin 6 parçası:
Parça	Ne anlama gelir	Örnek
arn	Her zaman "arn" yazar, sabittir	arn
partition	Hangi AWS dünyasında	aws (normal), aws-cn (Çin)
service	Hangi servis	s3, lambda, iam
region	Hangi coğrafi bölge	us-east-1, eu-west-1
account-id	Senin 12 haneli hesap numaran	123456789012
resource	Kaynağın adı	my-bucket, my-function
________________________________________
Önemli ince nokta — S3 vs Lambda:
S3 global bir servistir, dünyanın her yerinden erişilir. Bu yüzden ARN'de region ve account-id boş bırakılır: arn:aws:s3:::benim-bucket
Lambda ise bölgeye özgüdür, hangi bölgede çalıştığı önemlidir: arn:aws:lambda:us-east-1:123456789:function:benim-fonksiyon
________________________________________
ARN nerede kullanılır?
TASK 1'de Lambda'ya S3'e erişim izni verirken IAM policy içinde ARN yazarsın. Yani "bu Lambda fonksiyonu, şu S3 bucket'ına okuma yapabilir" demek için her ikisinin ARN'sini kullanırsın. Notlarında da geçen IAM, roller ve izinler tam da buraya bağlıdır. 

VIDEO-6 AWS KAVRAMLARI 
1. Depolama (Storage)
Ham veriyi saklamak için. AWS S3 ile GCP Cloud Storage neredeyse birebir aynı mantıkta çalışır, bucket oluşturursun, dosya atarsın. Data warehouse tarafında ise AWS Redshift sunucu kurman gerekir, BigQuery ise serverless yani direk SQL yazarsın, sunucu kurman gerekmez. Bu BigQuery'nin en büyük avantajı.
________________________________________
2. İşleme (Processing / ETL)
Veriyi ham halden temiz, analiz edilebilir hale getirmek için kullanılır.
AWS Glue ile GCP Dataflow arasındaki önemli fark şu: Glue daha çok batch ETL için, yani büyük veriyi toplu işlemek için kullanılır. Dataflow ise hem batch hem streaming yapabilir, yani hem toplu hem gerçek zamanlı veri işleyebilirsin.
Lambda ile Cloud Functions ise olay tetikli küçük işlemler için, TASK 1'de S3'e dosya gelince Lambda'nın tetiklenmesi tam bu kategoriye giriyor.
Kinesis ve Pub/Sub ise gerçek zamanlı veri akışı için. Örneğin bir web sitesinde her saniye yüzlerce kullanıcı tıklama yapıyor, bu tıklamaları anlık olarak işlemek istiyorsun.
________________________________________
3. Arşiv (Archive — Soğuk Depolama)
Artık sık kullanmadığın ama silmek de istemediğin veriyi çok ucuza saklamak için. AWS Glacier ile GCP Archive Storage arasındaki fark şu: ikisi de çok ucuz ama erişim yavaştır. Glacier'da veriye erişmek dakikalar hatta saatler sürebilir. Banka işlem kayıtları, eski log dosyaları, yasal zorunluluk nedeniyle saklanan veriler burada tutulur.
________________________________________
Tek cümlede hatırlama:
Kategori	AWS	GCP
Ham dosya	S3	Cloud Storage
Analiz	Redshift	BigQuery
ETL	Glue	Dataflow
Tetikleyici	Lambda	Cloud Functions
Gerçek zamanlı	Kinesis	Pub/Sub
Arşiv	S3 Glacier	Archive Storage


VIDEO-7 IAM HIZMETLERI		
IAM (Identity and Access Management) nedir?
AWS'deki güvenlik kapısı. "Kim, neye, ne yapabilir?" sorusunun cevabı. Bir şirkette güvenlik görevlisi gibi düşün — kimseyi izinsiz içeri almaz.
________________________________________
1. USER (Kullanıcı)
AWS'ye giriş yapan gerçek bir kişi. İki türlü giriş yapabilir:
•	Konsol girişi → kullanıcı adı + şifre ile AWS web arayüzüne girer
•	Access Key → programdan bağlanmak için kullanılır (Python, CLI gibi)
⚠️ Çok önemli kural: Root hesabı (hesabı açan ana hesap) günlük işlerde asla kullanılmaz. Her kişiye ayrı IAM User açılır.
________________________________________
2. GROUP (Grup)
Kullanıcıları bir araya toplayan klasör. Örnek:
DataEngineers grubu
├── ali
├── ayşe  
└── mehmet
Bu gruba "S3 okuma + Glue kullanma" izni verince, gruptaki herkes otomatik o izni alır. Tek tek her kullanıcıya izin vermek yerine gruba verirsin, çok pratik.
________________________________________
3. ROLE (Rol)
En kritik kavram! Role, insanlar için değil servisler için kimlik demek.
Şöyle düşün: Lambda fonksiyonun S3'e dosya yazmak istiyor. Lambda bir "insan" değil, şifre giremez. O yüzden ona bir Rol verirsin. Lambda o rolü giyer ve S3'e erişir.
Lambda Fonksiyonu
    ↓ üstlenir
IAM Role (lambda-s3-role)
    ↓ içinde
Policy: S3'e yazma izni var
TASK 1'de de tam bunu yapıyorsun — Lambda'ya S3 ve SNS erişimi için bir Role oluşturuyorsun.
________________________________________
4. POLICY (Politika)
İzinlerin yazıldığı JSON belgesi. 3 kritik alan var:
Alan	Ne anlama gelir	Örnek
Effect	İzin ver mi, engelle mi	Allow veya Deny
Action	Ne yapabilir	s3:GetObject, s3:PutObject
Resource	Hangi kaynakta	arn:aws:s3:::benim-bucket/*
Gerçek hayat örneği:
json
{
  "Effect": "Allow",
  "Action": ["s3:GetObject", "s3:PutObject"],
  "Resource": "arn:aws:s3:::benim-bucket/*"
}
Bu policy şunu söylüyor: "benim-bucket içindeki her dosyayı oku ve yaz"
________________________________________
Hepsinin ilişkisi tek şemada:
USER ──────→ GROUP ──────→ POLICY
 │                              ↑
 └──────→ ROLE ────────────────┘
              ↑
           Lambda
           EC2
           Glue
•	İnsanlar → User veya Group üzerinden Policy alır
•	Servisler → Role üzerinden Policy alır
________________________________________
TASK 1 ile bağlantısı:
Lambda fonksiyonu
    → IAM Role: "lambda-execution-role"
        → Policy 1: S3'e okuma/yazma izni
        → Policy 2: SNS'e mesaj gönderme izni
        → Policy 3: CloudWatch log yazma izni
Lambda bu rol olmadan S3'e tek satır bile yazamaz! Çoğu AWS hatası eksik IAM izninden kaynaklanır.

VIDEO-8  CLOUD PROVIDER

Cloud Provider nedir?
Kendi sunucunu satın alıp kurmak yerine, Amazon, Google veya Microsoft'un veri merkezlerinden bilgisayar, depolama ve yazılım kiralarsın. Elektrik faturası, soğutma, bakım — hepsi onların sorunu. Sen sadece kullandığın kadar ödersin.
________________________________________
AWS — Amazon Web Services Piyasanın lideri, 200'den fazla servisi var. 2006'da çıktı ve o günden beri 1. sırada. Neredeyse her iş için bir servisi mevcut. İş ilanlarında en çok AWS bilgisi istenir. Dezavantajı: bu kadar servis olunca ne kullanacağını bulmak bazen zor olabiliyor.
________________________________________
GCP — Google Cloud Platform Veri mühendisliği ve yapay zeka için en güçlü platform. BigQuery piyasanın en hızlı data warehouse servisi. Kubernetes'i Google icat etti, o yüzden GKE en olgun Kubernetes servisi. Dezavantajı: AWS'ye göre daha az yaygın, iş ilanı sayısı daha az.
________________________________________
Azure — Microsoft Azure Kurumsal şirketlerde en çok tercih edilen. Sebebi basit: şirketler zaten Windows, Office 365, Teams kullanıyor. Azure bunların hepsiyle doğrudan entegre oluyor. Dezavantajı: arayüzü diğerlerine göre biraz daha karmaşık.
________________________________________
Data Engineering için hangi provider daha önemli?
Provider	Neden öğrenmeli?
AWS	En yaygın, iş ilanlarında 1. sıra, S3 + Lambda + Glue + Redshift
GCP	BigQuery çok güçlü, veri projelerinde sıkça kullanılır
Azure	Kurumsal şirketlerde yaygın, Synapse + Data Factory


VIDEO-10  AWS DE LAMBDA 

Lambda nedir?
"Serverless" yani sunucusuz demek. Ama aslında sunucu var, sadece sen yönetmiyorsun. AWS hallediyor. Sen sadece kodunu yazarsın, gerisini düşünmezsin.
Klasik sunucu ile farkını şöyle düşün: Taksi kiralamak gibi. EC2 = arabayı satın aldın, kullansanda kullanmasanda masrafı var. Lambda = Uber, sadece bindiğin kadar ödersin.
________________________________________
Lambda nasıl çalışır?
4 adımda çok basit:
1. Bir olay olur     → S3'e dosya yüklendi
2. Lambda uyandı     → AWS otomatik başlatır
3. Kod çalışır       → Python kodun işler
4. Bitti, uyudu      → Para ödemeyi bıraktı
________________________________________
Tetikleyiciler — Lambda'yı ne uyandırır?
En önemlileri:
S3 Trigger → TASK 1'de tam bu var. raw/ klasörüne CSV yüklenince Lambda otomatik tetikleniyor ve doğrulama yapıyor.
API Gateway → Bir web sitesi "kullanıcı kaydol" dediğinde Lambda çalışır.
CloudWatch Events → "Her gece saat 02:00'de çalış" diyebilirsin. Cron job gibi.
________________________________________
Sınırlamalar — Dikkat edilmesi gerekenler:
15 dakika limiti → Lambda maksimum 15 dakika çalışabilir. Çok uzun sürecek işler için Glue veya EC2 kullanılır.
Cold Start → Lambda uzun süre kullanılmazsa "uyur". Tekrar çağırınca ilk başlamada biraz gecikme olur. Buna cold start denir.
________________________________________
TASK 1 ile bağlantısı:
S3 raw/ klasörüne CSV yüklendi
        ↓ (S3 trigger)
Lambda uyandı
        ↓
Kolonları kontrol etti
(Order ID, Date, Status, Category...)
        ↓              ↓
   ✅ Geçerliyse    ❌ Hatalıysa
   validated/       rejected/ + error.json
        ↓              ↓
        SNS → Email bildirimi gönder
________________________________________
Lambda için Python kodu nasıl görünür:
python
import boto3

def lambda_handler(event, context):
    # S3'ten dosya bilgisi gelir
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']
    
    # Dosyayı oku, kontrol et
    # Geçerliyse validated/'a kopyala
    # Hatalıysa rejected/'a kopyala
    # SNS ile bildir
lambda_handler her zaman başlangıç noktası — AWS bunu otomatik çağırır.

VIDEO-11 YAML

YAML nedir?
Yapılandırma dosyası yazmak için kullanılan bir format. JSON gibi ama çok daha okunması kolay. Cloud'da hemen her yerde karşına çıkar — Kubernetes, GitHub Actions, Docker, GCP IAM, AWS CloudFormation hepsi YAML kullanır.
________________________________________
3 temel kural — bunları bilmek yeterli:
1. Girinti çok önemli — TAB değil SPACE!
yaml
# ✅ Doğru
kisi:
  isim: Ali       # 2 boşluk
  yas: 25

# ❌ Yanlış — TAB kullandın, hata verir
kisi:
	isim: Ali
2. Liste yazmak için tire ( - ) kullanılır:
yaml
renkler:
  - kırmızı
  - mavi
  - yeşil
3. Yorum satırı için # kullanılır:
yaml
# Bu bir açıklama satırı
isim: Ali  # kişi adı
________________________________________
YAML vs JSON farkı neden önemli?
Notlarında da geçiyor: AWS IAM policy JSON ile yazılır, GCP IAM ise YAML ile yazılır. İkisi de aynı şeyi yapıyor ama yazım stili farklı.
yaml
# GCP IAM — YAML ile rol verme
bindings:
  - role: roles/storage.admin
    members:
      - user:ali@gmail.com
json
// AWS IAM — JSON ile izin verme
{
  "Effect": "Allow",
  "Action": "s3:*",
  "Resource": "*"
}
________________________________________
Cloud'da YAML nerede çıkar?
Yer	Ne için
GitHub Actions	"Kod push edince otomatik test çalıştır"
Kubernetes	"Bu container'ı 3 kopya çalıştır"
GCP IAM	"Bu kullanıcıya şu rolü ver"
AWS CloudFormation	"S3 bucket + Lambda + SNS oluştur"
Docker Compose	"Bu 3 servisi birlikte başlat"
Airflow	"Bu pipeline her gece çalışsın"
________________________________________
En önemli pratik bilgi — Infrastructure as Code:
YAML'ın en güçlü kullanımı şu: Normalde AWS konsolda elle tıklayarak S3, Lambda, SNS oluşturuyorsun. Bunu bir YAML dosyasına yazarsan aynı altyapıyı başka bir şirkette, başka bir projede tek komutla kurabilirsin. Bu yüzden notlarında "şirketler arası taşınabilirlik" olarak geçiyor


VIDEO-12 CREATE DATABRICKS
Databricks nedir?
Apache Spark üzerine kurulmuş bir veri platformu. Spark'ı tek başına kurmak çok zor ve karmaşık. Databricks bunu kolaylaştırıyor — sen sadece notebook açıp kod yazıyorsun, altyapıyı Databricks hallediyor. AWS, GCP ve Azure'nin üzerinde çalışır, yani cloud'dan bağımsız.
________________________________________
Apache Spark nedir? Neden lazım?
Normal Pandas ile 1 milyon satırı işleyebilirsin. Ama 1 milyar satır gelince Pandas çöker. Spark ise veriyi onlarca sunucuya böler, hepsinde aynı anda işler, sonuçları birleştirir. Buna "paralel işleme" denir. Databricks = Spark'ın kullanıcı dostu hali.
________________________________________
3 temel kavram:
Cluster → Spark'ın çalıştığı sunucu grubu. 1 Driver (yönetici) + N Worker (işçi) vardır. Worker sayısı arttıkça işlem hızlanır.
Notebook → Jupyter notebook gibi. Kod yazarsın, hemen çalıştırırsın, çıktıyı görürsün. Python, SQL, Scala destekler.
Delta Lake → Databricks'in özel tablo formatı. Normal CSV veya Parquet'e göre çok daha güçlü çünkü ACID işlem desteği var yani veri tutarlılığı garantili.
________________________________________
TASK 1 ile bağlantısı:
S3 validated/ klasöründeki temiz CSV
        ↓
Databricks Notebook'ta oku
        ↓
DataFrame ile analiz yap:
  - Hangi kategori en çok satış?
  - Hangi şehir en çok gelir?
  - Ortalama sepet değeri nedir?
        ↓
Sonuçları S3 gold/insights/ klasörüne yaz
Databricks'te bu soruları şöyle cevaplarsın:
python
# S3'ten veriyi oku
df = spark.read.csv("s3://bucket/validated/", header=True)

# En çok satan kategori
df.groupBy("Category").sum("Amount").orderBy("sum(Amount)", ascending=False).show()

# En çok gelir getiren şehir
df.groupBy("ship-state").sum("Amount").orderBy("sum(Amount)", ascending=False).show()

# Ortalama sepet değeri
df.agg({"Amount": "avg"}).show()

# Sonucu gold klasörüne yaz
df.write.parquet("s3://bucket/gold/insights/")
________________________________________
Databricks versiyonları — TASK 1 için hangisi?
Versiyon	Ücret	Ne zaman?
Community Edition	Ücretsiz	Öğrenmek için, TASK 1 için yeterli
Premium Trial	14 gün ücretsiz	Daha gelişmiş özellikler
Notlarında da geçtiği gibi Community Edition ile başla, işin bitince kaynakları sil

VIDEO-13 AMAZON REDSHIFT

Redshift nedir?
AWS'nin data warehouse servisi. "Veri ambarı" demek. Normal veritabanından tamamen farklı bir amaç için var. Normal MySQL veya PostgreSQL günlük işlemler için tasarlandı — kullanıcı kaydı, sipariş oluşturma gibi. Redshift ise analiz için tasarlandı — "geçen yıl en çok satan ürün hangisi, hangi şehirden en çok sipariş geldi" gibi sorular.
________________________________________
En önemli fark — Kolon bazlı depolama:
Normal DB satır satır okur. "Toplam geliri hesapla" dersen tüm satırları tek tek geçer. Redshift ise sadece gelir kolonunu okur, diğer kolonlara hiç bakmaz. Bu yüzden milyarlarca satırda bile çok hızlı çalışır.
Normal DB sorusu: SELECT SUM(gelir) FROM satislar
→ Her satırı okur: [Ali, 25, İstanbul, 500₺] ... 100M satır

Redshift:
→ Sadece gelir kolonunu okur: [500, 750, 300, ...] ⚡ çok hızlı
________________________________________
Mimari — Leader ve Compute Node:
Redshift tek sunucu değil, bir sunucu grubu. Leader Node sorguyu alır, parçalara böler, her Compute Node'a gönderir. Hepsi aynı anda çalışır, sonuçlar birleştirilir. Compute Node sayısı arttıkça hız artar.
________________________________________
Redshift Spectrum — Çok önemli özellik:
S3'teki ham dosyaları Redshift'e yüklemeden direkt SQL ile sorgulayabilirsin. Notlarında "Query over Data Lake — Athena / Redshift Spectrum" olarak geçiyor. Yani:
sql
-- S3'teki CSV dosyasını direkt sorgula
SELECT category, SUM(amount)
FROM s3://bucket/validated/*.csv
GROUP BY category
________________________________________
Redshift vs BigQuery — Hangisi daha iyi?
Özellik	Redshift	BigQuery
Sunucu	Cluster kurman gerekir	Serverless, direkt yaz
Fiyat	Saate göre öde	İşlenen veriye göre öde
Platform	Sadece AWS	Sadece GCP
Başlamak	Biraz karmaşık	Çok kolay
Güç	Çok güçlü	Çok güçlü
İkisi de çok güçlü. Sadece AWS kullanıyorsan Redshift, GCP kullanıyorsan BigQuery tercih edilir. Data engineering iş ilanlarında ikisi de sıkça isteniyor


VIDEO-14 

DMS nedir?
Database Migration Service — yani Veritabanı Taşıma Servisi. Bir şirket yıllardır kendi sunucusunda Oracle veya MySQL kullanıyor, artık AWS'ye geçmek istiyor. Ama veri çok büyük, sistem durdurulamıyor. DMS tam bu sorunu çözüyor — sistemi kapatmadan, veri kaybetmeden taşıma yapıyor.
________________________________________
En önemli özellik — Kesintisiz Çalışma:
Normal yöntemde veriyi taşımak için sistemi durdurursun, yedeği alırsın, yeni yere yüklersin. Bu saatler sürebilir ve sistem o süre boyunca çalışmaz. DMS ile sistem çalışırken taşıma yapılır, müşteri hiçbir şey fark etmez.
________________________________________
3 Migrasyon Türü:
Full Load → Tüm mevcut veriyi bir seferde kopyalar. 10 milyon satır varsa hepsini alır. Başlangıç geçişi için kullanılır.
CDC (Change Data Capture) → "Sürekli senkronizasyon" diye düşün. Kaynak DB'de bir değişiklik olunca anında hedefe de yazar. Yani taşıma sırasında gelen yeni veriler kaybolmaz.
Full Load + CDC → En yaygın kullanılan yöntem. Önce tüm veriyi taşır, sonra CDC ile değişiklikleri takip eder. Geçiş tamamlanınca yeni sisteme geçilir.
________________________________________
DMS'nin 3 Bileşeni:
Replication Instance → Taşımayı yapan AWS sunucusu
        ↓
Endpoints → Kaynak DB ve Hedef DB bağlantı bilgileri
        ↓
Migration Task → Ne taşınacak, hangi tablo, nasıl
________________________________________
DMS + SCT — İkisi birlikte çalışır:
Araç	Ne yapar
SCT (Schema Conversion Tool)	Tablo yapısını dönüştürür — Oracle SQL sözdizimini PostgreSQL SQL'e çevirir
DMS	Gerçek veriyi taşır — satırları, tabloları kopyalar
Örnek senaryo:
Şirketin Oracle DB'si var → AWS Aurora'ya geçmek istiyor

1. SCT çalıştır → Oracle tablo yapısını Aurora'ya uygun hale getir
2. DMS çalıştır → Milyonlarca satır veriyi taşı
3. CDC aç → Taşıma sırasında gelen yeni verileri de yakala
4. Test et → Her şey doğru mu kontrol et
5. Geçiş tamamlandı ✅
________________________________________
Data Engineering'de DMS neden önemli?
Gerçek projelerde çoğu şirketin eski sistemlerde veri var. Bu veriyi modern bir data warehouse'a taşımak gerekiyor. DMS bu köprüyü kuruyor. On-premise Oracle → AWS Redshift gibi bir geçiş tam DMS işi















