# wavlink-firmware
[Português](#português) · [English](#english)

## Português
OpenWrt 23.05.5 para o extensor Wi-Fi **Wavlink WL-WN575A4** (Aerial X, versão do Reino Unido), que não está na lista oficial do OpenWrt 23.05.

- **Hardware:** MediaTek MT7620A, 8 MB de flash, placa `575A4_530H4`.
- **Conteúdo:** descrição da placa (DTS), perfil de compilação e compilação automática no GitHub.
- **Compilar:** Actions → "Build OpenWrt for Wavlink WL-WN575A4" → Run workflow. As imagens ficam em *Artifacts*.
- **Por confirmar:** LEDs e botão de reset, herdados do WL-WN530HG4.

**Aviso:** gravar um firmware errado pode inutilizar o aparelho. Confirma o modelo da placa e guarda primeiro uma cópia da flash original, sobretudo da calibração do rádio.

**Licença:** GPL-2.0, a do OpenWrt, de onde deriva. Projeto independente, sem ligação à Wavlink.

## English
OpenWrt 23.05.5 for the **Wavlink WL-WN575A4** Wi-Fi extender (Aerial X, UK version), which is not in the official OpenWrt 23.05 device list.

- **Hardware:** MediaTek MT7620A, 8 MB flash, board `575A4_530H4`.
- **Contents:** board description (DTS), build profile and an automated GitHub build.
- **Build:** Actions → "Build OpenWrt for Wavlink WL-WN575A4" → Run workflow. The images appear under *Artifacts*.
- **Not confirmed yet:** LEDs and reset button, inherited from the WL-WN530HG4.

**Warning:** flashing the wrong firmware can brick the device. Check your board model and back up the original flash first, above all the radio calibration data.

**Licence:** GPL-2.0, the same as OpenWrt, from which it derives. Independent project, not affiliated with Wavlink.
