# Acabou a cota de builds do EAS: dá para gerar o AAB na sua máquina

> **Em uma frase:** `expo prebuild` mais Gradle local, com a chave de assinatura baixada do Expo e mais memória para a JVM.

**Plataforma:** Expo (EAS Build), Android, Gradle · **Impacto:** atualização do app travada até o mês virar · **Visto em:** dez/2026

## O sintoma

O EAS recusou o build com a mensagem de que a conta já tinha usado os builds Android do plano gratuito no mês:

```
used its Android builds from the Free plan this month
```

## Como resolver

**1. SDK e JDK.** Android SDK com cmdline-tools e licenças aceitas (`sdkmanager --licenses`) e JDK 17. O Gradle baixa NDK, build-tools e platform sozinho.

**2. Chave de assinatura.** A chave que o EAS gerou mora no Expo. O caminho interativo é `eas credentials` (Android, keystore, download). Para automatizar, a API GraphQL da Expo (`https://api.expo.dev/graphql`) devolve keystore e senhas para quem está logado. Guarde fora do repositório.

**3. Projeto nativo.**

```bash
npx expo prebuild -p android --no-install
```

O `prebuild` troca os scripts `android` e `ios` do `package.json` para `expo run:*`. Se o seu fluxo usa `expo start`, volte os scripts. Depois:

- crie `android/local.properties` com `sdk.dir=<caminho do SDK>`;
- ajuste o `versionCode` em `android/app/build.gradle`;
- configure `signingConfigs.release` lendo a chave de fora do repositório.

**4. Memória.** Com o padrão, o build estourou com erro de Metaspace no ksp do `expo-updates`. Em `android/gradle.properties`:

```properties
org.gradle.jvmargs=-Xmx6144m -XX:MaxMetaspaceSize=2048m
kotlin.daemon.jvmargs=-Xmx3072m -XX:MaxMetaspaceSize=1536m
```

Cuidado ao acrescentar linhas nesse arquivo. Se a linha nova grudar na anterior (arquivo sem quebra de linha no fim), o autolinking do Expo falha com:

```
Process 'command 'node'' finished with non-zero exit value 1
```

**5. Build.**

```bash
cd android
./gradlew bundleRelease --no-daemon    # AAB para a loja
./gradlew assembleRelease --no-daemon  # APK para testar
```

Confira a assinatura com `jarsigner -verify` e procure um trecho do código novo dentro do `index.android.bundle`, para ter certeza de que o JS embarcado é o atual. A primeira build leva uns 25 minutos.

## A armadilha do depois

Com `autoIncrement`, o EAS controla o `versionCode` remotamente e não sabe do build local. Antes do próximo `eas build`, suba a versão remota acima da que você usou (`eas build:version:set`), senão a loja recusa o pacote por versão repetida.

## Como evitar desde o início

- Deixe o build local funcionando antes de precisar dele. No dia da emergência, uma tarde de configuração mais 25 minutos de build é tempo demais.

## Para saber mais

- [Expo: App version management](https://docs.expo.dev/build-reference/app-versions/)
