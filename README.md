# Yayıncı web sitesi

Yayıncı iOS uygulamasının ana sayfası ve gizlilik politikası. Google OAuth uygulamasını
"üretim" durumuna almak için Google bu iki sayfanın herkese açık adresini istiyor.

- Ana sayfa: https://yayinci.bahceliler.net/
- Gizlilik politikası: https://yayinci.bahceliler.net/gizlilik (İngilizcesi aynı sayfada, `#en`)

## Coolify

1. New Resource → Public/Private Repository → `https://github.com/sessizz/yayinci`, branch `main`.
2. Build Pack: **Dockerfile** (Base Directory `/`, Dockerfile `/Dockerfile`).
3. Ports Exposes: `80`.
4. Domains: `https://yayinci.bahceliler.net`
5. Deploy. Sağlık kontrolü: `/healthz`.

DNS: `yayinci.bahceliler.net` için Coolify sunucusunun IP'sine bir A kaydı gerekir.

## Yerelde deneme

```bash
docker build -t yayinci-web . && docker run --rm -p 8080:80 yayinci-web
```

Sonra http://localhost:8080 ve http://localhost:8080/gizlilik
