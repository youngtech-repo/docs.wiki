# 🔄 Como Atualizar o WhatsTV — Guia de Atualização Manual

> Guia passo a passo para baixar e aplicar a versão mais recente do **WhatsTV** a partir do repositório oficial de releases.

---

## 📋 Sumário

- [Visão Geral](#-visão-geral)
- [Requisitos](#-requisitos)
- [Entendendo a Nomenclatura dos Pacotes](#-entendendo-a-nomenclatura-dos-pacotes)
- [Passo 1 — Acessar a Página de Releases](#-passo-1--acessar-a-página-de-releases)
- [Passo 2 — Baixar o Pacote Mais Recente](#-passo-2--baixar-o-pacote-mais-recente)
- [Passo 3 — Descompactar o Pacote](#-passo-3--descompactar-o-pacote)
- [Passo 4 — Substituir os Arquivos da Instalação](#-passo-4--substituir-os-arquivos-da-instalação)
- [Passo 5 — Validar a Atualização](#-passo-5--validar-a-atualização)
- [Solução de Problemas](#-solução-de-problemas)
- [Próximos Passos](#-próximos-passos)

---

## 🔎 Visão Geral

A atualização do **WhatsTV** é feita de forma **manual**, substituindo os arquivos da instalação atual pelos arquivos da versão mais recente, disponibilizada na página oficial de releases.

**Tempo estimado:** 5 minutos.

> ⚠️ **Atenção:** feche o WhatsTV antes de iniciar o processo. Arquivos em uso pelo sistema não podem ser substituídos, o que pode causar falhas na atualização.

---

## ✅ Requisitos

- WhatsTV **já instalado** na máquina *(veja: [Como instalar o WhatsTV](https://github.com/youngtech-repo/docs/wiki/Como-instalar-o-WhatsTV))*;
- Acesso à internet para download do pacote;
- Permissão para **modificar arquivos** na pasta de instalação;
- WhatsTV **fechado** durante a substituição dos arquivos.

---

## 🏷️ Entendendo a Nomenclatura dos Pacotes

Os pacotes de atualização seguem o padrão abaixo:

```
WhatsTV - 804 15.04.2026.zip
```

| Elemento | Significado |
|---|---|
| `WhatsTV` | Nome do produto |
| `804` | **Número da versão** (build) |
| `15.04.2026` | **Data de liberação** (dd.mm.aaaa) |

> 💡 **Dica:** para identificar o pacote mais recente, procure sempre o **maior número de versão** ou a **data de liberação mais atual**.

---

## 🌐 Passo 1 — Acessar a Página de Releases

1. Abra o navegador e acesse a página oficial de releases:

```
https://whatstv.com.br/releases
```

2. Entre na pasta **`Insiders`**.

---

## ⬇️ Passo 2 — Baixar o Pacote Mais Recente

1. Localize o pacote **mais atual** dentro da pasta `Insiders`, conforme a [nomenclatura explicada acima](https://github.com/youngtech-repo/docs/wiki/Como-atualizar-o-WhatsTV#%EF%B8%8F-entendendo-a-nomenclatura-dos-pacotes);
2. Clique no arquivo para iniciar o **download** do `.zip`;
3. Aguarde a conclusão do download.

---

## 📦 Passo 3 — Descompactar o Pacote

1. Localize o arquivo `.zip` baixado (por padrão, na pasta **Downloads**);
2. Clique com o **botão direito** sobre o arquivo;
3. Selecione a opção **"Extrair para..."** e informe o destino:

```
C:\WhatsTV
```

4. Aguarde a extração de todos os arquivos.

---

## 🗂️ Passo 4 — Substituir os Arquivos da Instalação

1. Abra a pasta `C:\WhatsTV` com os arquivos extraídos;
2. Selecione **todos os arquivos** e copie:
   - **`Ctrl + A`** → seleciona tudo;
   - **`Ctrl + C`** → copia;
3. Navegue até a **pasta de instalação do WhatsTV**;
4. Cole os arquivos com **`Ctrl + V`**;
5. Quando o Windows perguntar se deseja **substituir os arquivos existentes**, confirme a substituição em **"Substituir os arquivos no destino"**.

> ⚠️ **Importante:** a confirmação da substituição é essencial para que a atualização seja aplicada corretamente. Se nenhum arquivo for substituído, verifique se você está colando na pasta de instalação correta.

---

## 🧪 Passo 5 — Validar a Atualização

1. Abra o **WhatsTV** normalmente;
2. Verifique se o sistema inicia sem erros;
3. Confirme se o **número da versão** exibido corresponde ao pacote baixado;
4. Realize um **teste funcional** (ex.: exibição de um slide na vitrine) para garantir que tudo está operando corretamente.

✅ **Pronto!** O WhatsTV está atualizado para a versão mais recente.

---

## 🧯 Solução de Problemas

| Problema | Possível Solução |
|---|---|
| Erro ao substituir arquivos ("arquivo em uso") | Feche o WhatsTV (verifique também a bandeja do sistema) e repita a colagem |
| A versão não mudou após atualizar | Confirme se os arquivos foram colados na **pasta de instalação correta** |
| O WhatsTV não abre após a atualização | Repita o processo de extração e substituição; se persistir, reinstale a versão |
| Não encontro o pacote mais recente | Ordene os arquivos da pasta `Insiders` por data ou nome |

Se o problema persistir, **entre em contato com nossa equipe de suporte**.

---

## 🚀 Próximos Passos
 
- 📖 [Como instalar o WhatsTV](Como-instalar-o-WhatsTV)
- 💾 [Instalação e atualização quando se tem um backup](Instala%C3%A7%C3%A3o-e-atualiza%C3%A7%C3%A3o-quando-se-tem-um-backup)
- 🖼️ [Como Instalar o Mural Interativo (MI)](Como-Instalar-o-Mural-Interativo-%28MI%29)
- ⚠️ [Problemas que podem afetar no funcionamento do WhatsTV](Problemas-que-podem-afetar-no-funcionamento-do-WhatsTV)
- 💬 [Falar com o suporte](#) <!-- adicionar link/canal de suporte -->

---

*Documentação mantida pela equipe **YouOn / WhatsTV**. Última atualização: Julho de 2026.*