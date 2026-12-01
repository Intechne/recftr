# Güvenlik Politikası

recfturkiye.com (RECF Türkiye) Intechne Teknoloji A.Ş. tarafından işletilir.

## Güvenlik açığı bildirimi

Bir güvenlik açığı bulduğunuzu düşünüyorsanız lütfen **herkese açık issue açmayın**. Ayrıntıları
**destek@recfturkiye.com** adresine "GÜVENLİK" konu başlığıyla gönderin:

- Etkilenen adres veya bileşen
- Açığı yeniden üretme adımları
- Olası etki

Bildirimleri aldığımızı en geç 5 iş günü içinde doğrularız. Lütfen bildirim değerlendirilip giderilene kadar
açığı paylaşmayın; kişisel verilere erişmeyin, verileri değiştirmeyin veya silmeyin ve hizmeti aksatacak
testlerden (DoS, spam, sosyal mühendislik) kaçının.

## Kapsam

- recfturkiye.com ve alt alan adları
- Bu depodaki kaynak kod

## Gizli bilgiler

Bu depoya hiçbir gizli değer (anahtar, şifre, bağlantı dizesi) commit'lenmez. Ortam değişkenleri yalnız Vercel
proje ayarlarında tutulur; şablon için `.env.example` dosyasına bakın.
## Kaynak depoda tutulmayan dosyalar
- Gerçek `.env` dosyaları, veritabanı bağlantı parolaları, API anahtarları ve MFA sırları
- Özel anahtarlar, servis hesabı kimlik bilgileri ve araçların erişim belirteçleri
- Veritabanı yedekleri, kişisel veri içeren dışa aktarımlar ve tarayıcı oturum kayıtları
- Ayrıntılı pentest raporları ve özel güvenlik denetimi çıktıları
Bu dosyaları erişimi kısıtlı bir arşivde veya sır yöneticisinde tutun. `.env.example`
yalnızca yer tutucu değerler içermelidir. Uygulamanın kurulum SQL dosyaları ve güvenlik
regresyon testleri kaynak kodun parçasıdır; gerçek kimlik bilgileri içermemelidir.
`.gitignore`, önceden commit'lenmiş bir dosyayı veya Git geçmişini temizlemez.
Bir sır paylaşılmışsa önce ilgili hizmette iptal edin veya değiştirin; ardından Git geçmişi,
PR ekleri, CI çıktıları ve önbellekler için ayrı temizlik yapın. Geçmişi yeniden yazmak
mevcut klonları etkilediği için ekip ile koordine edilmelidir.
