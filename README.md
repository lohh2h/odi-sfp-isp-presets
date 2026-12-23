<p align="center">
  <a href="README.md" title="Português"><img src="https://flagcdn.com/32x24/br.png" alt="BR" width="32" height="24"></a>
  &nbsp;&nbsp;&nbsp;
  <a href="README.en.md" title="English"><img src="https://flagcdn.com/32x24/us.png" alt="US" width="32" height="24"></a>
</p>

# ODI SFP Stick — Interface Web Customizada & Presets da Comunidade

Projeto comunitário que traz uma **interface Web moderna, responsiva e em Português/Inglês** junto com um **catálogo colaborativo de presets de operadoras GPON/XPON** (VLAN, Prioridade, Multicast, PPPoE/IPoE/Bridge, MTU, Modo OLT e DNS) para o módulo **ODI DFP-34X-2C2 SFP Stick**.

> [!IMPORTANT]
> **Aviso de Desenvolvimento (Código Aberto):** Este projeto está em evolução contínua. Algumas funções ainda podem estar incompletas ou apresentar bugs em cenários específicos de OLT/provedor. **O código é totalmente aberto** — se você encontrar algum problema, sentir falta de algum recurso ou quiser ajudar a melhorar a interface e os presets, fique à vontade para abrir uma **Issue** ou enviar um **Pull Request**!

> [!NOTE]
> **Base do Firmware:** Esta interface foi desenvolvida sobre a imagem de firmware open-source **[ODI-OSS (AndreZiviani/odi-oss)](https://github.com/AndreZiviani/odi-oss)**, mantendo a base confiável do projeto original e adicionando melhorias visuais e novas ferramentas para facilitar o uso no dia a dia.

---

## Principais Alterações e Recursos Adicionados
- **Visual Moderno e Responsivo:** interface redesenhada com **Tema Escuro (padrão)** e **Tema Claro**, adaptando-se automaticamente a telas de desktop, tablet e celular.
- **Português (PT-BR) e Inglês (EN):** seletor de idioma no topo com tradução instantânea e persistência local.
- **Mapa de Rede Interativo:** status GPON em tempo real (`O5`, `O3`, `LOS`), animação visual de tráfego (Download/Upload) e acesso rápido às VLANs, Porta Host SFP, Telefonia e Slots Flash.
- **Varredura de VLANs OLT (OMCI):** modal dedicado para escanear, renomear e aplicar VLANs detectadas via OMCI (`ME 84` / `ME 171`).
- **Presets de Operadoras da Comunidade:** perfis pré-configurados (Vivo 1/2, Oi Fibra / V.tal, TIM, Claro e provedores regionais) com sincronização direta deste repositório GitHub.
- **Configuração Avançada Completa:**
  - **XPON & OMCI:** Registro XPON, Capacidade OMCI (`Equipment ID`, `Vendor Product Code`, `OMCC Version`), GPON CTC (`LOID`), Serviços OLT, Topologia de Dados e Navegador MIB.
  - **Compatibilidade Ampliada de OLTs:** perfis prontos para Huawei, Nokia/Alcatel, ZTE, FiberHome, Datacom, Intelbras/Parks, C-Data/VSol/BDCOM e Calix/Adtran.
  - **Rede & DNS:** suporte a Bridge, IPoE (DHCP), PPPoE, IP Dinâmico/Estático, Clonagem de MAC e DNS predefinidos IPv4/IPv6 (Cloudflare, Google, Quad9, AdGuard e OpenDNS).
  - **TR-069 (CWMP) & Sistema:** configuração completa de cliente TR-069/ACS (ou bloqueio de gerenciamento remoto da OLT), gerenciamento Dual-Slot e Modo Seguro (Rollback).

---

## Visual da Interface

### Tela de Login
![Tela de Login](docs/preview_login.png)

### Mapa de Rede
![Mapa de Rede](docs/network_map_v2.png)

### Painel de Status (IPv4 / IPv6 & 2.5G / SerDes)
![Status](docs/preview_status.png)

### Configuração WAN XPON
![WAN XPON](docs/xpon_wan_clean.png)

### Presets de Operadoras da Comunidade
![Logos Operadoras](docs/preview_presets_logos.png)

![Presets](docs/preview_presets.png)

---

## Como Sincronizar os Presets na Interface
Na interface Web do SFP Stick, acesse **Avançado → Rede → WAN XPON** e clique em **↻ Sincronizar GitHub**.  
Os presets atualizados são baixados diretamente de:
```text
https://raw.githubusercontent.com/lohh2h/odi-sfp-isp-presets/main/presets.json
```

---

## Como Contribuir
Toda ajuda da comunidade é muito bem-vinda! Você pode contribuir de duas formas:

1. **Adicionando sua operadora ou região no `presets.json`:** abra um **Pull Request** (ou uma **Issue** com os dados).
2. **Melhorando a interface ou corrigindo bugs:** faça um fork do repositório, implemente sua melhoria e envie um **Pull Request**.

> [!WARNING]
> **Privacidade:** Nunca envie dados pessoais nos presets ou issues (como seu GPON SN real, MAC pessoal ou usuário/senha particular). Compartilhe apenas os parâmetros genéricos/padrão da operadora.

### Exemplo de preset no `presets.json`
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

---

## Créditos
- Firmware base open-source **ODI-OSS** para o **ODI DFP-34X-2C2 GPON SFP Stick** (Linux 6.18, drivers e userland próprios): **[AndreZiviani/odi-oss](https://github.com/AndreZiviani/odi-oss)**
