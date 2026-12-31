# MOTO-G35-DONT-KILL-MY-APP
Esta correção torna possível manter vários aplicativos em segundo plano por mais tempo, facilitando tarefas.

# Correção de multitarefa e retenção de apps

## Moto G35 5G — Android 15

Este relatório descreve uma correção testada em um Motorola Moto G35 5G com Android 15 para reduzir o encerramento de aplicativos ao alternar entre eles.

Os objetivos são:

- manter vários aplicativos em segundo plano por mais tempo;
- permitir trocar para ler um código SMS e retornar ao aplicativo anterior;
- manter apps de mensagens, música, mapas e trabalho ativos;
- reduzir reinícios causados pelo standby, pelo LMK e pela pressão de memória;
- evitar root e alterações permanentes no sistema.

## Resultado obtido

A correção foi aplicada em:

- 77 aplicativos instalados pelo usuário;
- 15 aplicativos essenciais do sistema;
- 90 pacotes únicos no total.

Nenhum app foi desinstalado ou desativado. Nenhum dado foi apagado. Nenhum parâmetro interno do LMK foi alterado diretamente.

Um teste com o GreenTuber reproduzindo música, com outro aplicativo em primeiro plano e a tela ligada, manteve o GreenTuber ativo por mais de 11 minutos.

O registro anterior mostrou que o problema pode ter causas distintas:

- pressão de memória — `LOW_MEMORY`;
- pressão de memória de app cache — `Watermark Pressure`;
- pressão de swap — `SwapUsage Pressure`;
- remoção manual da tarefa — `USER REQUESTED / REMOVE TASK`.

As permissões abaixo reduzem os encerramentos por standby e pressão moderada de memória. Elas não impedem uma limpeza manual no seletor de aplicativos recentes e não garantem permanência sob pressão extrema.

## Correção simples: um único aplicativo

Use esta opção para apps específicos, como um tocador de música, navegador ou aplicativo de trabalho.

### GreenTuber

```bat
adb shell cmd appops set by.green.tuber RUN_IN_BACKGROUND allow
adb shell cmd appops set by.green.tuber RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +by.green.tuber
```

### Brave

```bat
adb shell cmd appops set com.brave.browser RUN_IN_BACKGROUND allow
adb shell cmd appops set com.brave.browser RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.brave.browser
```

Substitua o nome do pacote por outro app instalado:

```bat
adb shell cmd appops set NOME_DO_PACOTE RUN_IN_BACKGROUND allow
adb shell cmd appops set NOME_DO_PACOTE RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +NOME_DO_PACOTE
```

## Correção abrangente: todos os aplicativos instalados pelo usuário

No Windows PowerShell:

```powershell
$packages = adb shell pm list packages -3

foreach ($entry in $packages) {
    $package = $entry -replace '^package:', ''

    adb shell cmd appops set $package RUN_IN_BACKGROUND allow
    adb shell cmd appops set $package RUN_ANY_IN_BACKGROUND allow
    adb shell cmd deviceidle whitelist +$package
}
```

Para cada pacote, o script aplica:

- `RUN_IN_BACKGROUND=allow`;
- `RUN_ANY_IN_BACKGROUND=allow`;
- inclusão na whitelist do `DeviceIdle`.

## Correção de aplicativos essenciais do sistema

Os aplicativos a seguir receberam a mesma correção:

```bat
adb shell cmd appops set com.google.android.apps.messaging RUN_IN_BACKGROUND allow
adb shell cmd appops set com.google.android.apps.messaging RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.google.android.apps.messaging

adb shell cmd appops set com.android.phone RUN_IN_BACKGROUND allow
adb shell cmd appops set com.android.phone RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.android.phone

adb shell cmd appops set com.google.android.dialer RUN_IN_BACKGROUND allow
adb shell cmd appops set com.google.android.dialer RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.google.android.dialer

adb shell cmd appops set com.android.server.telecom RUN_IN_BACKGROUND allow
adb shell cmd appops set com.android.server.telecom RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.android.server.telecom

adb shell cmd appops set com.whatsapp RUN_IN_BACKGROUND allow
adb shell cmd appops set com.whatsapp RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.whatsapp

adb shell cmd appops set com.google.android.gms RUN_IN_BACKGROUND allow
adb shell cmd appops set com.google.android.gms RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.google.android.gms

adb shell cmd appops set com.android.musicfx RUN_IN_BACKGROUND allow
adb shell cmd appops set com.android.musicfx RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.android.musicfx

adb shell cmd appops set com.google.android.apps.youtube.music RUN_IN_BACKGROUND allow
adb shell cmd appops set com.google.android.apps.youtube.music RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.google.android.apps.youtube.music

adb shell cmd appops set com.google.android.calendar RUN_IN_BACKGROUND allow
adb shell cmd appops set com.google.android.calendar RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.google.android.calendar

adb shell cmd appops set com.google.android.deskclock RUN_IN_BACKGROUND allow
adb shell cmd appops set com.google.android.deskclock RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.google.android.deskclock

adb shell cmd appops set com.android.nfc RUN_IN_BACKGROUND allow
adb shell cmd appops set com.android.nfc RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.android.nfc

adb shell cmd appops set com.android.bluetooth RUN_IN_BACKGROUND allow
adb shell cmd appops set com.android.bluetooth RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.android.bluetooth

adb shell cmd appops set moe.shizuku.privileged.api RUN_IN_BACKGROUND allow
adb shell cmd appops set moe.shizuku.privileged.api RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +moe.shizuku.privileged.api

adb shell cmd appops set com.android.settings RUN_IN_BACKGROUND allow
adb shell cmd appops set com.android.settings RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.android.settings

adb shell cmd appops set com.android.cellbroadcastreceiver RUN_IN_BACKGROUND allow
adb shell cmd appops set com.android.cellbroadcastreceiver RUN_ANY_IN_BACKGROUND allow
adb shell cmd deviceidle whitelist +com.android.cellbroadcastreceiver
```

Lista resumida dos pacotes essenciais:

- `com.google.android.apps.messaging` — Mensagens.
- `com.android.phone` — Telefone.
- `com.google.android.dialer` — Discador.
- `com.android.server.telecom` — Serviço de chamadas.
- `com.whatsapp` — WhatsApp.
- `com.google.android.gms` — Google Play Services.
- `com.android.musicfx` — Reprodução musical.
- `com.google.android.apps.youtube.music` — YouTube Music.
- `com.google.android.calendar` — Contatos/Agenda.
- `com.google.android.deskclock` — Relógio.
- `com.android.nfc` — NFC.
- `com.android.bluetooth` — Bluetooth.
- `moe.shizuku.privileged.api` — Shizuku.
- `com.android.settings` — Configurações.
- `com.android.cellbroadcastreceiver` — Mensagens de emergência.

## Lista completa dos aplicativos instalados pelo usuário corrigidos (ocultada) 

```text
ocultados - busque os seus e faça com os seus, exemplo:

com.mercadolibre
pdf.pdfreader.viewer.editor.free
com.google.android.safetycore
br.com.gabba.Caixa
com.google.android.apps.adm
com.google.android.apps.walletnfcrel
br.gov.ma.ssp.rgdigital
com.shinokai.app
com.instagram.android
com.google.android.apps.subscriptions.red
```

## Ativação da RAM virtual

O Motorola oferece RAM virtual baseada em ZRAM.

```bat
adb shell settings put global ram_boost 1
adb shell settings put global ram_boost_auto 1
adb reboot
```

O ZRAM comprime páginas pouco usadas da RAM e reduz parte da pressão sobre a memória física. O ZRAM não substitui RAM física e não altera a prioridade dos processos no LMK.

Estado confirmado no dispositivo testado:

- `ram_boost=1`;
- `ram_boost_auto=1`;
- aproximadamente 2,598 GB reservados para swap;
- ZRAM ativo.

## Verificação

Verifique um aplicativo específico:

```bat
adb shell appops get by.green.tuber
adb shell cmd deviceidle whitelist
adb shell dumpsys meminfo by.green.tuber
```

Verifique processos ativos:

```bat
adb shell ps -A
```

Verifique o histórico de encerramento:

```bat
adb shell dumpsys activity exit-info by.green.tuber
```

Verifique o estado da RAM virtual:

```bat
adb shell settings get global ram_boost
adb shell settings get global ram_boost_auto
adb shell dumpsys meminfo
```

## Teste recomendado

1. Abra o aplicativo que deve ficar em segundo plano.
2. Inicie uma reprodução, navegação ou outra operação contínua.
3. Pressione Home ou troque para outro aplicativo.
4. Use o segundo aplicativo por vários minutos.
5. Não limpe o aplicativo manualmente no seletor de aplicativos recentes.
6. Retorne ao primeiro aplicativo.

Esse teste separa os seguintes cenários:

- encerramento por AppIdle;
- encerramento por pressão de memória;
- encerramento por remoção manual da tarefa;
- reinício interno do aplicativo.

## Como reverter

### Reverter um único aplicativo

```bat
adb shell cmd appops set by.green.tuber RUN_IN_BACKGROUND deny
adb shell cmd appops set by.green.tuber RUN_ANY_IN_BACKGROUND deny
adb shell cmd deviceidle whitelist -by.green.tuber
```

Substitua `by.green.tuber` pelo pacote que deseja reverter.

### Reverter todos os aplicativos instalados pelo usuário

```powershell
$packages = adb shell pm list packages -3

foreach ($entry in $packages) {
    $package = $entry -replace '^package:', ''

    adb shell cmd appops set $package RUN_IN_BACKGROUND deny
    adb shell cmd appops set $package RUN_ANY_IN_BACKGROUND deny
    adb shell cmd deviceidle whitelist -$package
}
```

### Reverter a RAM virtual

```bat
adb shell settings put global ram_boost 0
adb shell settings put global ram_boost_auto 0
adb reboot
```

## Limitações

- Não exige root.
- Não garante permanência sob pressão extrema de memória.
- Não impede que o usuário limpe o app manualmente no seletor de aplicativos recentes.
- Não substitui um serviço em primeiro plano implementado corretamente pelo aplicativo.
- Não altera diretamente os parâmetros internos do LMK.
- Aplicativos mal implementados podem encerrar seus próprios processos independentemente das permissões.
- Atualizações do Android ou da Motorola podem restaurar ou alterar estas políticas.
