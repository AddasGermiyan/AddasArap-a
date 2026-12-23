# AddasArapça (Android APK)

Arapça metinleri harekeleme, kelime defteri, çeviri ve oyunlar uygulaması.
Bu depo, tek dosyalık web uygulamasını (`www/index.html`) Capacitor ile Android uygulamasına çevirir.
APK'yı GitHub Actions sizin yerinize derler; bilgisayarınıza bir şey kurmanız gerekmez.

## APK nasıl alınır
1. GitHub'da yeni bir depo oluşturun ve bu klasörün **tüm içeriğini** (`.github` klasörü dahil) yükleyin.
2. Deponuzda **Actions** sekmesine gidin. "APK olustur" çalışması otomatik başlar (başlamazsa soldan seçip **Run workflow**).
3. Yeşil tik görününce çalışmaya tıklayın, en alttaki **Artifacts** bölümünden `AddasArapca-apk` dosyasını indirin.
4. İnen zipten `app-debug.apk` çıkar. Telefona gönderip açın; "bilinmeyen kaynaklardan yükleme" izni isteyebilir.

## Güncelleme
`www/index.html` dosyasını yeni sürümüyle değiştirip commit edin; APK yeniden derlenir.
Verileriniz uygulamanın içinde saklanır. APK'yı eskisinin üstüne kurarsanız (aynı paket adı) veriler korunur,
yine de önce uygulamadaki **Yedekle** düğmesiyle yedek almanız önerilir.

## Notlar
- Word aktarma ve yedekleme dosyaları Android'in "Paylaş" menüsüyle kaydedilir/gönderilir.
- Uygulama adı: AddasArapça, paket adı: `com.addas.arapca` (`capacitor.config.json` içinde değiştirilebilir).
- Simge: `icons/icon.png` (512x512).
