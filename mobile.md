# Moto G2 (2014 Titan) - XT1068
Página dedicada ao unlock e uso de ROMs Android sem qualquer aplicação ~~google~~

![MotoG2Titan2014](imagens/Titan_Front_BLK.png)

[Moto G (2nd generation)](https://en.wikipedia.org/wiki/Moto_G_(2nd_generation))

>The 2014 Moto G is the successor to Motorola's best selling phone of the same name. It features a 5" 720p IPS LCD display, 1.2GHZ quad-core Cortex-A7, 1GB of RAM and either 8GB or 16GB or internal storage. It has an 8MP primary camera and 2MP secondary camera. The Moto G is powered by a non-removable 2070mAh battery. Software-wise, the Moto G runs on pure Android, with no custom launcher to be seen. There's also an optional dual-SIM device variant for those are regular travellers.

~ via https://forum.xda-developers.com/moto-g-2014

Outra opção, UBports, ou seja, Ubuntu mobile, [UBports Welcomes Moto G2 as First Community Device](https://ubports.com/blog/ubports-blog-1/post/a-titan-in-the-community-93)

### Índice
1. [Objectivo](#Objectivo)
2. [Links](#Links)
3. [Tools](#Tools)
4. [Procedimento Unlock](#Executar_Unlock)
5. [Procedimento ROMs](#Instalar_ROM)
6. [Apps Livres](#Apps_Livres)






#### Objectivo
Fazer unlock e instalar ROM, LineageOS no Moto G2 Titan (2014) por forma a retirar todas as aplicações da ~~google~~, usando apenas a versão open source do Android.

[![Unlocking Motorola Bootloader on Linux with Fastboot Moto G Android Lollipop](http://img.youtube.com/vi/XedyPLzXKSk/0.jpg)](https://hooktube.com/watch?v=XedyPLzXKSk "VIDEO - Unlocking Motorola Bootloader on Linux with Fastboot Moto G Android Lollipop")

#### Links
* [Unlocking Motorola Bootloader on Linux with Fastboot Moto G Android Lollipop](https://hooktube.com/watch?v=XedyPLzXKSk)
* [UNLOCK YOUR BOOTLOADER](https://motorola-global-portal.custhelp.com/app/standalone/bootloader/unlock-your-device-a)
* [UNLOCK YOUR BOOTLOADER / STEP 2 - GET YOUR DEVICE ID & UNLOCK CODE](https://motorola-global-portal.custhelp.com/app/standalone%2Fbootloader%2Funlock-your-device-b/session/L3RpbWUvMTUyMzcyMjExOC9zaWQvZlVmdlplWWZ3NTZNa0pMa2UydGZtWmRYUTNZYyU3RURzM1ZKTEtpYjRGZWRvNWtwZXNIbV9WeEYyd2tSWGdzT1dEX2RqTHBPckVwYVlZNjRiaVp4ZHl3TUE3YjFGS01OeWVaeUZNWFU4d0hGbFFkRUV6YSU3RXF2bFdHdyUyMSUyMS9wdGEvMQ==)
* [Install LineageOS on titan](https://wiki.lineageos.org/devices/titan/install)
* [How to root and install TWRP recovery on Moto G2 2014](https://www.droidthunder.com/root-install-twrp-recovery-moto-g2-2014/)
* [ADB and Fastboot commands](https://www.rootjunky.com/learn-android/adb-and-fastboot-setup-commands/)
* [How to Avoid Funding the American Deep State | Minds](https://www.minds.com/KevinSarpei/blog/how-to-avoid-funding-the-american-deep-state-857779708451414016)
* [Privacy on Android: A Definitive Guide - YouTube](https://www.youtube.com/watch?v=WSNGK9gmdpg)
* [Tips for Android power users : thehatedone](https://old.reddit.com/r/thehatedone/comments/b782mi/tips_for_android_power_users/)



#### Tools
* [TWRP for titan](https://dl.twrp.me/titan/)
* [Builds for titan - LineageOS](https://download.lineageos.org/titan)
* [addonSU - LineageOS extras](https://download.lineageos.org/extras)
* [LineageOS for microG](https://lineage.microg.org/ "Access all the Google services
without proprietary closed software")
* [Nanolx.org Downloads Archive](https://downloads.nanolx.org/NanoDroid/Stable/)
* [[2019.3.28] Magisk v19.0 - Root & Universal Systemless Interface [Android 4.2+]](https://forum.xda-developers.com/apps/magisk/official-magisk-v7-universal-systemless-t3473445)
* [Simple Mobile Tools](https://www.simplemobiletools.com/)

#### App Store
* [f-droid](https://f-droid.org)
* [Aptoide | Transfere, encontra e partilha os melhores jogos e apps para Android](https://pt.aptoide.com/)
* [fossdroid](https://fossdroid.com/)
* [yalpstore](https://github.com/yeriomin/YalpStore)

#### Projectos
* [These are the best custom ROMs for Android | AndroidPIT](https://www.androidpit.com/best-custom-roms-for-android#Lineage-microg)
* [LineageOS – LineageOS Android Distribution](https://www.lineageos.org/)
* [Replicant](https://www.replicant.us/)
* [Resurrection Remix OS | Get Resurrected](https://www.resurrectionremix.com/)
* [/e/ solutions – /e/](https://e.foundation/e-solutions/)


Software a instalar numa distro GNU/Linux, meu caso [Debian](https://www.debian.org/) ou derivados como a [MXLinux](https://mxlinux.org/)

``` shell
#apt install android-tools-adb android-tools-fastboot abootimg
```

#### Executar Unlock
Antes de mexer, fazer backup de tudo o que precisamos, como por exemplo, fotografias, SMS, contactos etc uma vez que por motivos de segurança **assim que colocarmos o código enviado pela Motorola o telemóvel fará RESET e apagará os dados todos.**

Para o backup das SMS, usando a loja livre [F-Droid](https://f-droid.org/) instalar e configurar a aplicação [SMS Backup+](https://f-droid.org/en/packages/com.zegoggles.smssync/) que irá efectuar o backup para a conta de email do ~~google~~ que está configurada no telemóvel.

Os contactos também estarão na conta da ~~google~~.

Antes de iniciar o processo, há que colocar o Moto G2 em modo Programador:
```
Definições -> Acerca do telefone -> Número de compilação (neste tocar 7 vezes e aparece a mensagem que entrou no modo programador)
```
Nas Definições irá aparecer *Opções de programador*, colocar activa caso o botão esteja desligado e depois activar a opção *Depuração USB*

```
Definições -> Opções de programador (activar botão caso não esteja activo) -> Depuração USB
```
Depois destes passos iniciais, ligamos um cabo USB, pode ser o que vem com o Moto G2 ao nosso GNU/Linux e efectuamos os seguintes comandos:

1. fazer reboot usando as tools instaladas acima
```
#adb reboot bootloader
```
podemos ver se o nosso GNU/Linux detectou o Moto G2 executando
```
#adb devices
```
podemos ter de ir dar o OK no Moto G2 após dar-mos o comando para reboot, por vezes ele pede para identificar o dispositivo que está a tentar ligar-se a ele, tipo chave RSA como se fosse uma ligação ssh.

se tudo correr bem deveremos ficar com algo semelhante à imagem seguinte:

![reboot](imagens/fastbootmotog2.jpg)













#### Apps_Livres
[Simple Mobile Tools](https://simplemobiletools.github.io/ "Simple Mobile Tools")

*"A group of simple, stupid, open source Android apps with customizable widgets, without annoying ads and unnecessary permissions."*

[Signal](https://signal.org/ "Signal")

*"Fast, simple, secure. Privacy that fits in your pocket."*

[Riot](https://about.riot.im/ "Riot")

*"Chat descentralizado, encriptado & colaborativo alimentado por [matrix]"*

[Telegram Messenger](https://telegram.org/)

[Why Isn’t Telegram End-to-End Encrypted by Default?  – Telegraph](http://telegra.ph/Why-Isnt-Telegram-End-to-End-Encrypted-by-Default-08-14)

>"I've been getting this question more often this year. It's based on the wrong assumption that some other popular messaging apps such as WhatsApp are "end-to-end encrypted by default", while Telegram is not. This post is intended to disprove this myth that has been so carefully crafted by Facebook/WhatsApp marketing efforts. Let’s start from the basics."
