# ODI SFP Stick — Presets de Operadoras da Comunidade

Repositório comunitário de presets GPON/XPON (VLAN, Prioridade, Multicast, PPPoE/IPoE/Bridge, MTU e Modo OLT) para a interface Web do **ODI DFP-34X-2C2 SFP Stick**.

## Visual da Interface

### Mapa de Rede (Tema Escuro)
![Mapa de Rede](docs/preview_network_map.png)

### Configuração WAN XPON & Presets
![WAN XPON](docs/preview_xpon_wan.png)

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
- Este projeto é baseado na imagem de firmware open-source **ODI-OSS** para o **ODI DFP-34X-2C2 GPON SFP Stick** (Linux 6.18, drivers e userland próprios).
- Repositório oficial do firmware base: **[AndreZiviani/odi-oss](https://github.com/AndreZiviani/odi-oss)**
