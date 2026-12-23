# ODI SFP Stick — Interface Customizada & Presets da Comunidade

Repositório comunitário de presets GPON/XPON (VLAN, Prioridade, Multicast, PPPoE/IPoE/Bridge, MTU e Modo OLT) e customizações da interface Web para o **ODI DFP-34X-2C2 SFP Stick**.

> **Nota sobre o projeto:** Esta interface é baseada na imagem de firmware open-source **[ODI-OSS (AndreZiviani/odi-oss)](https://github.com/AndreZiviani/odi-oss)**, sobre a qual foram feitas alterações visuais completas e a inclusão de novos recursos para facilitar a configuração no dia a dia.

## Alterações e Recursos Incluídos
- **Nova Interface Web (Tema Escuro / Claro):** layout moderno inspirado em roteadores TP-Link, totalmente responsivo (desktop, tablet e celular).
- **Suporte a Português (PT-BR) e Inglês (EN):** troca instantânea de idioma com persistência.
- **Mapa de Rede Interativo:** visualização de status GPON (O5/O3/LOS), animação de tráfego (Download/Upload) e acesso rápido às VLANs, Host SFP, Telefonia e Slots Flash.
- **Varredura de VLANs OLT (OMCI):** modal dedicado para escanear, renomear e aplicar VLANs detectadas na OLT.
- **Presets de Operadoras da Comunidade:** perfis prontos (Vivo 1/2, Oi Fibra / V.tal, TIM, Claro, Regional) sincronizáveis diretamente com este repositório GitHub.
- **Configuração Avançada Completa:** XPON Registration, OMCI Capability, GPON CTC (LOID), Serviços OLT, Topologia OMCI, Navegador MIB, DNS predefinidos IPv4/IPv6 (Cloudflare, Google, Quad9, AdGuard, OpenDNS) e gerenciamento Dual-Slot / Modo Seguro.

## Visual da Interface

### Mapa de Rede
![Mapa de Rede](docs/preview_network_map.png)

### Painel de Status (IPv4 / IPv6 & 2.5G / SerDes)
![Status](docs/preview_status.png)

### Configuração WAN XPON
![WAN XPON](docs/preview_xpon_wan.png)

### Presets de Operadoras da Comunidade
![Logos Operadoras](docs/preview_presets_logos.png)

![Presets](docs/preview_presets.png)

## Como sincronizar na interface do SFP Stick
Na interface Web do stick, acesse **Avançado → Rede → WAN XPON** e clique em **↻ Sincronizar GitHub**.
Os novos presets são baixados diretamente de:
`https://raw.githubusercontent.com/lohh2h/odi-sfp-isp-presets/main/presets.json`

## Como contribuir com sua operadora / região
1. Abra um **Pull Request** editando o arquivo `presets.json` (ou abra uma **Issue** informando os dados).
2. **Nunca envie dados pessoais** (seu GPON SN real, MAC pessoal, usuário/senha pessoal). Envie apenas os parâmetros padrão da operadora/região.
3. Exemplo de variação no `presets.json`:
```json
{
  "id": "vivo_sp1",
  "label": "Vivo 1 (SP / Telefônica)",
  "vid": "10",
  "pri": "0",
  "mc": "20",
  "ct": "PPPoE",
  "mtu": "1492",
  "user": "cliente@cliente",
  "pass": "cliente",
  "olt": "Standard ITU-T G.988"
}
```

## Créditos
- Firmware base open-source **ODI-OSS** para o **ODI DFP-34X-2C2 GPON SFP Stick** (Linux 6.18, drivers e userland próprios): **[AndreZiviani/odi-oss](https://github.com/AndreZiviani/odi-oss)**
