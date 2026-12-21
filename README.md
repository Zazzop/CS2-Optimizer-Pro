# CS2 Optimizer Pro

> **Bu repo şu an çalışmıyor.** Uygulamanın kaynak kodu (`src/` ve `public/` klasörleri) repoda yok. Yalnızca yapılandırma dosyaları var, bu yüzden `npm run build` ve `npm run dev` hata verir.

## Bu ne olacaktı?

`metadata.json` dosyasındaki açıklama: "Windows için CS2 input lag düşürücü ve FPS artırıcı mobil uyumlu web uygulaması."

Kalan dosyalara göre uygulama Google AI Studio'da hazırlanmış. Angular 21 ile yazılmış, sunucu tarafında çalıştırılıyor (SSR), görünümü Tailwind CSS ile yapılmış ve Gemini API'yi kullanıyor.

## Kaynak kodu nerede olabilir?

Repoda tek bir commit var ve `src/` o commit'te de yok, yani git geçmişinden geri getirilemez. Bakılacak en iyi yer uygulamanın AI Studio sayfası:

https://ai.studio/apps/8dea4af1-d9fe-47b8-a884-b9678dc93e7c

1. Sayfayı, uygulamayı hazırladığın Google hesabıyla aç.
2. Uygulama açılıyorsa kodu indir.
3. `src/` ve `public/` klasörlerini bu reponun köküne kopyala.

## Kod bulunursa önce düzeltilecekler

- **Gemini anahtarı herkese görünür.** `npm run dev`, `GEMINI_API_KEY` değerini `--define` ile uygulama koduna yazıyor. Tarayıcı kodunda kullanılan bir değer, sayfayı açan herkes tarafından okunabilir. Gemini isteğini `src/server.ts` içinden yap ve anahtarı orada `process.env.GEMINI_API_KEY` ile oku. O zamana kadar uygulamayı gerçek bir anahtarla yayınlama.
- **`npm run dev` Windows'ta çalışmayabilir.** Komuttaki `${DISABLE_HMR:+...}` yazımı bash'e özgü, Windows komut satırı bunu tanımaz. Uygulama Windows kullanıcıları için olduğundan bu bölüm çıkarılmalı.
- **`npm run dev` ağa açık.** `--host=0.0.0.0`, geliştirme sunucusunu aynı ağdaki herkese açar. Yalnızca kendi bilgisayarında deneyeceksen `--host=localhost` yeterli.

## Şimdilik ne kullanabilirsin?

Bir web sayfası Windows ayarlarını değiştiremez. Ayarları gerçekten uygulayan araçlar ayrı repolarda:

- [CS2-Competitive-Optimizer](https://github.com/Zazzop/CS2-Competitive-Optimizer): ölçüm yapan, önizleme gösteren ve değişiklikleri geri alabilen komut satırı aracı.
- [CS2-Windows-Boost](https://github.com/Zazzop/CS2-Windows-Boost): Windows ayarları için PowerShell betiği.
- [CS2-Knowledgebase](https://github.com/Zazzop/CS2-Knowledgebase): nişangâh oluşturucu ve oyuncu ayarları için web sayfası.
