# RZone — Builds para Windows

Repositório de distribuição das versões compiladas do **RZone**, um aplicativo
Windows de comunicação em grupo: servidores/grupos com canais, chat de texto,
mensagens diretas, amigos, chamadas de voz e **compartilhamento de tela + áudio**
em tempo real — tudo passando por um servidor central próprio.

> Código-fonte **não** fica aqui. Este repositório existe só para guardar e
> distribuir os executáveis prontos (`.exe`).

---

## Download rápido

| Versão | Data | Executável | Tamanho | Notas |
|--------|------|-----------|---------|-------|
| **3.3.0** *(mais recente)* | 13/12/2026 | [RZone-3.3.0.exe](https://github.com/Rasmessinn/Rzone/raw/main/downloads/RZone-3.3.0.exe) | ~105 MB | Reforma visual completa: paleta mais profunda, cards com borda, botões com gradiente e estilo "ghost", composer arredondado, menus/tooltips/scrollbars polidos |
| 3.2.11 | 08/12/2026 | [RZone-3.2.11.exe](https://github.com/Rasmessinn/Rzone/raw/main/downloads/RZone-3.2.11.exe) | ~105 MB | Botão "Exportar diagnóstico" + painel de opções ao compartilhar |

> Sempre pegue a versão **mais alta** — elas são acumulativas.

## Como instalar

1. Baixe o `.exe` da versão mais recente na tabela acima.
2. O Windows SmartScreen pode avisar *"aplicativo desconhecido"* — o arquivo é
   seguro; clique em **Mais informações → Executar assim mesmo**.
3. Não precisa instalar nada: o `.exe` é autocontido (portable). Salve numa
   pasta de sua preferência e execute.

## O que é cada coisa

- **Projeto (RZone)** — o aplicativo completo: cliente Windows (PySide6/Qt),
  protocolo próprio e servidor central. O código vive no repositório privado
  do servidor; aqui entram só os binários.
- **Versão (ex.: `3.2.9`)** — um recorte do projeto num ponto no tempo, no
  formato `MAJOR.MINOR.PATCH`:
  - `MAJOR` — mudança grande/incompatível;
  - `MINOR` — família nova de funcionalidades;
  - `PATCH` — correções e melhorias compatíveis entre si.
- **Build / executável (`.exe`)** — o projeto empacotado com PyInstaller num
  arquivo único: já inclui Python, Qt e todas as dependências. Quem baixa não
  precisa instalar mais nada.
- **Release** — o ato de publicar uma versão. Aqui, cada release é um commit
  nesta branch `main` adicionando um novo `.exe` à pasta `downloads/` —
  o histórico de commits deste repositório é a linha do tempo das versões.
- **Git LFS** — os `.exe` passam de 100 MB, então são armazenados via *Git
  Large File Storage*. Se você clonar o repo em vez de baixar pelo link,
  precisa ter `git lfs` instalado.

## Conectando ao servidor

O app já sai configurado para o servidor oficial
(`rasmessin.dkawasaka.com:47900`, TLS). Basta abrir, criar conta ou entrar, e
usar. O endereço do servidor não aparece para usuários comuns.

## Requisitos

- Windows 10 ou 11 (64-bit)
- ~150 MB de espaço livre
- Para compartilhar tela: Windows 10 1903+ (captura WGC; GPU ajuda, mas não é
  obrigatória)
- Para compartilhar áudio: driver de saída WASAPI (padrão do Windows)

---

*Builds gerados com [Devin](https://devin.ai) via PyInstaller.*
