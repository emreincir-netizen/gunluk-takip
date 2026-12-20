# Güvenlik Politikası

## Desteklenen sürüm

Yalnızca yayındaki güncel sürüm desteklenir:
https://emreincir-netizen.github.io/gunluk-takip/ (bu deponun `main` dalı).
Ayrı sürüm numarası yoktur; düzeltmeler doğrudan bu sürüme yapılır.

## Sayfanın güvenlik yapısı

- Sunucu tarafı yoktur. Notlar yalnızca kullanıcının kendi tarayıcısında
  (`localStorage`) saklanır; hiçbir yere gönderilmez.
- Sayfa dış kaynak (yazı tipi, betik, görsel) yüklemez.
- İçerik güvenlik politikası (CSP) tarayıcıya hiçbir dış bağlantıya izin
  vermemesini söyler (`default-src 'none'`). Yalnızca sayfanın kendi betiği
  ve stili, sha256 özetleriyle çalışır.
- Kullanıcının yazdığı metin her zaman düz metin olarak basılır (HTML olarak
  yorumlanmaz).
- Site yalnızca HTTPS üzerinden sunulur.

Bilinen sınır: Notlar bilgisayarda şifrelenmeden durur. Aynı bilgisayarı ve
tarayıcı profilini kullanan biri notları görebilir. Bu yüzden müşteri adı yerine
baş harf veya kısa kod kullanın.

## Güvenlik açığı bildirme

Lütfen açığı herkese açık bir "Issue" olarak **yazmayın**. Bunun yerine bu
deponun **Security** sekmesindeki **Report a vulnerability** düğmesiyle gizli
olarak bildirin:
https://github.com/emreincir-netizen/gunluk-takip/security/advisories/new

Bildirimde şunlar yardımcı olur: sorunun kısa tanımı, nasıl tekrarlanacağı,
kullanılan tarayıcı ve sürümü.
