# Shadow Survivor - APK (primeiro port para celular)

Jogo: Shadow Survivor v5 Melhorado, com menu, Heróis, Gacha Banner das Sombras,
Configurações e o Boss Magmor, o Slime Infernal.

## O que tem aqui
- `www/index.html` - o jogo completo, arquivo único
- `capacitor.config.json` - appId `com.everton.shadowsurvivor`, nome Shadow Survivor
- `package.json` - dependências do Capacitor 6
- `.github/workflows/build-apk.yml` - gera o APK grátis no GitHub Actions

## Jeito mais fácil e grátis de gerar o APK
1. Cria um repositório no GitHub e sobe essa pasta inteira
2. No GitHub, vai em Actions > Build APK > Run workflow
3. Quando terminar, baixa o arquivo `shadow-survivor-apk` (app-debug.apk)
4. Manda o APK no celular, toca para instalar e permite instalar de fonte desconhecida

## Jeito no PC com Android Studio
1. Instala o Node.js e o Android Studio
2. Nessa pasta, roda: `npm install` e depois `npx cap add android`
3. Roda: `npx cap sync android` e `npx cap open android`
4. No Android Studio, Build > Build App Bundle(s) / APK(s) > Build APK(s)

O APK gerado é um debug APK, para testar com os amigos. Para publicar na Play Store,
depois precisa gerar um APK assinado (release).
