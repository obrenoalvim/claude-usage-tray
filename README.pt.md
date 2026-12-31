<div align="center">

<img src=".github/logo.svg" alt="Logo do Claude Usage Tray" width="120" height="120">

# Claude Usage Tray

**Seu uso de 5 horas do Claude Code, sempre visível na bandeja do Windows.**<br>
Verde, laranja ou vermelho num relance, com aviso antecipado quando o ritmo semanal vai bater o limite. Você nunca precisa abrir o Claude Code só pra conferir um número.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/obrenoalvim/claude-usage-tray?style=flat&logo=github&color=fbbf24)](https://github.com/obrenoalvim/claude-usage-tray/stargazers)
[![Windows](https://img.shields.io/badge/Windows-0078D6?logo=windows&logoColor=white)](#pré-requisitos)
[![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?logo=powershell&logoColor=white)](scripts/taskbar-usage.ps1)

[English](README.md) · **Português**

[O que mostra](#o-que-mostra) · [Início rápido](#início-rápido) · [Pré-requisitos](#pré-requisitos) · [Instalar](#instalar) · [Limitações](#limitações) · [Perguntas frequentes](#perguntas-frequentes)

<img src=".github/social-preview.png" alt="claude-usage-tray: Your Claude Code usage, in the Windows tray." width="860">

</div>

---

Um ícone na bandeja do Windows que mostra o percentual de uso da sua janela de 5 horas no Claude Code. Ele atualiza sozinho. Você nunca precisa abrir o Claude Code só pra conferir um número.

## O que mostra

| Cor do ícone | Significado |
|---|---|
| Verde | Abaixo de 70% da janela de 5 horas |
| Laranja | Entre 70% e 89% |
| Vermelho | 90% ou mais, ou um ritmo semanal que vai bater 100% antes do reset |
| Cinza | Último valor conhecido, antigo depois de 15 minutos sem sessão ativa |

Passe o mouse por cima pra ver o percentual exato, quando ele reseta, e o uso da janela semanal (7 dias).

O ícone também acompanha a taxa de consumo semanal. Se o ritmo atual vai bater 100% **antes** do reset semanal natural, o ícone fica vermelho antes da hora e o tooltip mostra uma estimativa de quanto tempo falta pra esgotar. Você descobre antes de ficar preso num modelo degradado no meio de uma tarefa, não depois.

Clica com o botão direito no ícone pra alternar entre **Português** e **English**. A escolha fica salva e sobrevive a reinícios.

## Início rápido

1. Instale o plugin [claude-hud](https://github.com/jarrodwatts/claude-hud) e configure como sua statusline (veja [Pré-requisitos](#pré-requisitos)).
2. Clone este repo e abra o PowerShell nele.
3. Rode:

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1
```

## Pré-requisitos

- Windows
- [Claude Code](https://claude.com/claude-code) instalado, logado com assinatura **Pro ou Max** (conta só com API key não recebe dado de rate-limit, então o ícone nunca vai mostrar número)
- Plugin [claude-hud](https://github.com/jarrodwatts/claude-hud) instalado **e configurado como sua statusline**. Só instalar o plugin não basta. Dentro do Claude Code, roda nessa ordem:
  1. `/plugin marketplace add jarrodwatts/claude-hud`
  2. `/plugin install claude-hud@claude-hud`
  3. `/reload-plugins`
  4. `/claude-hud:setup`
  5. Reinicia o Claude Code por completo (não só reload) pra ele pegar a config nova de statusline

  Se algum passo falhar, olha o [README do claude-hud](https://github.com/jarrodwatts/claude-hud#readme).

## Instalar

Clona este repo, abre PowerShell nele e roda:

```powershell
powershell -ExecutionPolicy Bypass -File install.ps1
```

O script faz quatro coisas:

1. Copia `scripts/taskbar-usage.ps1` pra `%USERPROFILE%\.claude\scripts\`
2. Liga `externalUsageWritePath` no config do claude-hud, sem mexer no resto das suas configurações
3. Registra o ícone pra abrir no login, pela pasta Startup do Windows
4. Sobe o ícone na hora

Ele não mexe em nenhuma credencial. Só lê o arquivo de snapshot que o claude-hud já escreve localmente.

### Desinstalar

```powershell
powershell -ExecutionPolicy Bypass -File uninstall.ps1
```

### Deixa uma IA fazer por você

Aponta qualquer instância de Claude Code, ou outro agente coding, pra este repo e pede algo como:

> "Lê o README.md e o install.ps1 desse repo e replica a instalação aqui."

O `install.ps1` é idempotente e comentado o bastante pra um agente seguir os mesmos passos na mão: copiar o script, editar o config.json do claude-hud, gerar o launcher .vbs, colocar na pasta Startup.

## Limitações

- O ícone só aparece no **monitor principal**. É limitação do Windows. Nenhum ícone de bandeja duplica num segundo monitor, nem os nativos.
- O ícone só atualiza enquanto uma sessão do Claude Code roda, já que essa sessão é a única fonte do dado de rate-limit. Depois de 15 minutos sem sessão ativa, ele mostra o último percentual conhecido em cinza, marcado como antigo no tooltip. Só cai pro "-" se nunca teve nenhuma leitura.

---

## Perguntas frequentes

**Preciso de assinatura Pro ou Max?**
Sim. Contas que usam só API key não recebem dado de rate-limit, então a bandeja não tem número pra mostrar.

**Ele mexe nas minhas credenciais?**
Não. Só lê o arquivo de snapshot que o claude-hud já escreve localmente.

**Por que o ícone está cinza?**
Nenhuma sessão do Claude Code rodou nos últimos 15 minutos, então o valor é o último conhecido. Ele atualiza quando uma sessão rodar de novo.

**Como removo?**
Rode o `uninstall.ps1`, como mostrado em [Desinstalar](#desinstalar).

## Mais do mesmo autor

- [**claude-terminal-hub**](https://github.com/obrenoalvim/claude-terminal-hub): app desktop que lista suas sessões do Claude Code e retoma em até quatro painéis de terminal.
- [**claude-code-wrapped**](https://github.com/obrenoalvim/claude-code-wrapped): transforma seu histórico de sessões num poster compartilhável.
- [**zero-drift**](https://github.com/obrenoalvim/zero-drift): skill que mantém sessões longas ancoradas.

## Contribuindo

Bug ou ideia? Abra uma issue ou um PR. Veja o [CONTRIBUTING.pt-BR.md](CONTRIBUTING.pt-BR.md) e o [changelog](CHANGELOG.md).

## Licença

[MIT](LICENSE)

---

<div align="center">

Se a bandeja te poupou de um rate limit surpresa, uma ⭐ ajuda outras pessoas que usam Claude Code a encontrar o projeto.

<sub>**Tópicos:** claude-code · claude · anthropic · claude-hud · system-tray · usage-monitor · usage-tracking · rate-limiting · windows · powershell</sub>

</div>
