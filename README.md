# Asus T100TAF / T100TA audio fix (bytcr-rt5640, SOF)

Hi! This is for all the nerds playing around with old devices instead of throwing them away and getting new ones! Enjoy!

## Problem / Problema
With SOF, internal audio (bytcr-rt5640) hangs after a few seconds with a loud beep, on speakers and jack. Bluetooth works. SST legacy driver does not hang but plays slow (~0.733x).

Con SOF, el audio interno (bytcr-rt5640) se cuelga a los pocos segundos con un pitido fuerte, por altavoces y jack. Bluetooth funciona. El driver heredado SST no se cuelga pero suena lento (~0,733x).

## Fix / Solución
Deep package C-states (Bay Trail bug 109051) break SOF. Limit them in GRUB:

Los C-states profundos de paquete (bug Bay Trail 109051) rompen SOF. Limítalos en GRUB:

```
GRUB_CMDLINE_LINUX_DEFAULT='quiet splash intel_idle.max_cstate=2'
sudo update-grub
```
Reboot. This keeps POLL, C1 and C6N, disabling C6S/C7/C7S. Also keep:
Reinicia. Quedan POLL, C1 y C6N, fuera C6S/C7/C7S. Mantén también:
```
# /etc/modprobe.d/sof-debug.conf
options snd_sof sof_debug=1
```

## Distortion / Distorsión
If it distorts above ~65% volume, Speaker gain is too high (+6 dB at 35/39). Set it to 27 (-6 dB) and save:
Si distorsiona desde ~65% de volumen, la ganancia Speaker está alta (+6 dB en 35/39). Ponla a 27 (-6 dB) y guarda:
```
amixer -c 0 sset Speaker 27
sudo alsactl store
```

## Microphone / Micrófono
Internal mic on IN1 works. If quiet, raise ADC Boost one step:
El micrófono interno en IN1 funciona. Si se oye bajo, sube ADC Boost un paso:
```
amixer -c 0 sset 'ADC Boost' 1
sudo alsactl store
```

## Verified / Verificado
Asus T100TAF, Ubuntu 26.04.1, kernel 7.0.0-56: 20 minutes MP3 loop, no hang, no beep, no distortion at 80% volume. Camera shutter click and microphone also work.

Asus T100TAF, Ubuntu 26.04.1, kernel 7.0.0-56: 20 minutos de MP3 en bucle, sin cuelgue, sin pitido y sin distorsión al 80% de volumen. Clic de obturador y micrófono también funcionan.

If this helped you and you want to say thanks, send an email to murakami06@protonmail.com so I can keep track of who used it.
Si te ha servido y quieres dar las gracias, manda un correo a murakami06@protonmail.com para hacer seguimiento de quién lo ha utilizado.
