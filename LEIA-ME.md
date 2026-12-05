# Olho no Dinheiro — gerar o APK

Este projeto empacota o site como app Android (Capacitor). O APK é compilado
de graça pelo GitHub, sem precisar instalar nada no computador.

## Passo a passo (pelo GitHub)

1. Crie uma conta em github.com (se ainda não tiver).
2. Clique em **New repository**, dê o nome `olho-no-dinheiro` e crie.
3. Envie TODO o conteúdo desta pasta (inclusive a pasta oculta `.github`)
   usando **Add file > Upload files**. Dica: arraste a pasta já descompactada.
4. Abra a aba **Actions**. O fluxo "Gerar APK" começa sozinho (leva uns 5 a 8 min).
   Se não começar, clique em "Gerar APK" e depois em **Run workflow**.
5. Quando terminar (check verde), abra a execução e baixe **olho-no-dinheiro-apk**
   em "Artifacts". Dentro do zip está o `app-debug.apk`.
6. Passe o APK para o celular e instale. O Android vai pedir para permitir
   "instalar apps de fontes desconhecidas".

## Alternativa: compilar no computador

Precisa de Node 20+, JDK 17 e Android Studio.

    npm install
    npx cap add android
    npx capacitor-assets generate --android
    npx cap sync android
    npx cap open android

No Android Studio: Build > Build APK(s).

## Atualizar o site dentro do app

Troque o arquivo `www/index.html` pelo novo e rode o fluxo de novo
(ou `npx cap sync android` e recompile).

## Observações

- O APK gerado é de teste (debug). Para publicar na Play Store é preciso
  assinar uma versão release (AAB) e ter conta de desenvolvedor Google.
- O app abre os dados que estão dentro do próprio `index.html` e funciona offline.
  Os dados continuam de exemplo até conectarmos o portal real.
