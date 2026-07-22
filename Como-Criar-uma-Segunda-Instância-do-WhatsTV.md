# 🖥️ Como Criar uma Segunda Instância do WhatsTV

> Guia técnico para executar **duas instâncias independentes do WhatsTV** na mesma máquina, duplicando a pasta de instalação e ajustando os arquivos de configuração para que cada instância use sua **própria base de dados** e seus **próprios layouts**.

---

## 📋 Sumário

- [Visão Geral](#-visão-geral)
- [Antes de Começar](#-antes-de-começar)
- [Passo 1 — Instalar a Primeira Instância (Padrão)](#-passo-1--instalar-a-primeira-instância-padrão)
- [Passo 2 — Duplicar a Pasta de Instalação](#-passo-2--duplicar-a-pasta-de-instalação)
- [Passo 3 — Apontar a Nova Base de Dados (dbconfigwin.ini)](#-passo-3--apontar-a-nova-base-de-dados-dbconfigwinini)
- [Passo 4 — Apontar a Nova Pasta de Layouts (WhatsTV.ini)](#-passo-4--apontar-a-nova-pasta-de-layouts-whatstvini)
- [Passo 5 — Testar o Isolamento das Instâncias](#-passo-5--testar-o-isolamento-das-instâncias)
- [Ponto de Atenção — Compartilhamento Indevido](#-ponto-de-atenção--compartilhamento-indevido)
- [Solução de Problemas](#-solução-de-problemas)
- [Próximos Passos](#-próximos-passos)

---

## 🔎 Visão Geral

Em alguns cenários é necessário rodar **duas instâncias do WhatsTV** na mesma máquina — por exemplo, para operar dois números de WhatsApp ou duas vitrines diferentes. A técnica consiste em:

```
Instalar a 1ª instância → Duplicar a pasta → Renomear → Reapontar a base de dados → Reapontar os layouts
```

As **duas modificações principais** são feitas em dois arquivos de configuração da nova pasta:

| Arquivo | O que ele aponta | Novo destino |
|---|---|---|
| `DBConfig.ini` | Arquivo de **banco de dados** | `C:\WhatsTV2\Base\WHATSTV.FDB` |
| `WhatsTV.ini` | Pasta de **layouts** | `C:\WhatsTV2\Layouts` |

**Tempo estimado:** 15 minutos.

---

## ✅ Antes de Começar

- A primeira instância deve estar **instalada e funcionando** normalmente;
- **Feche o WhatsTV** antes de copiar a pasta;
- Tenha em mente o **nome da segunda instância** (neste guia usaremos `WhatsTV2`, mas pode ser `WhatsTVBG` ou outro de sua preferência).

---

## 📦 Passo 1 — Instalar a Primeira Instância (Padrão)

A instalação padrão é a **primeira instância**, localizada em:

```
C:\WhatsTV
```

Se ela ainda não existe, siga o guia oficial: 📖 [Como instalar o WhatsTV](Como-instalar-o-WhatsTV)

---

## 📁 Passo 2 — Duplicar a Pasta de Instalação

1. Com o WhatsTV **fechado**, abra o **Explorador de Arquivos** e acesse o disco `C:\`;
2. **Copie** a pasta `WhatsTV` (`Ctrl + C`) e **cole** no próprio `C:\` (`Ctrl + V`);
3. Será criada a pasta:

```
C:\WhatsTV - Copia
```

4. **Renomeie** essa pasta para o nome da segunda instância. Neste guia:

```
C:\WhatsTV2
```

> ⚠️ **Importante:** a partir daqui, **todas as modificações serão feitas na pasta `C:\WhatsTV2`**. A pasta original `C:\WhatsTV` permanece intocada.

---

## 🗄️ Passo 3 — Apontar a Nova Base de Dados (DBConfig.ini)

Dentro da pasta do WhatsTV existe uma pasta **`Base`**, onde fica o **arquivo de banco de dados** (`WhatsTV.fdb`). O arquivo **`DBConfig.ini`** é quem aponta para esse banco — e, na cópia, ele ainda aponta para a pasta **antiga**.

1. Na nova pasta, abra o arquivo com o **Bloco de Notas**:

```
C:\WhatsTV2\DBConfig.ini
```

2. Localize a linha que aponta para o arquivo de banco de dados -> **1=C:\WhatsTV\Base\WHATSTV.FDB**
3. **Altere o caminho** para a pasta da nova instância:

```ini
C:\WhatsTV2\Base\WHATSTV.FDB
```

4. **Salve** o arquivo (`Ctrl + S`).

---

## 🎨 Passo 4 — Apontar a Nova Pasta de Layouts (WhatsTV.ini)

Agora o mesmo ajuste para os **layouts**:

1. Na nova pasta, abra o arquivo com o **Bloco de Notas**:

```
C:\WhatsTV2\WhatsTV.ini
```

2. Localize a linha que aponta para a **pasta de layouts** -> **CaminhoLayouts=C:\WhatsTV\Layouts\**
3. **Altere o caminho** para:

```ini
C:\WhatsTV2\Layouts
```

4. **Salve** o arquivo (`Ctrl + S`).

> ✅ Essas são as **duas principais modificações**. Com elas, a segunda instância passa a usar sua própria base e seus próprios layouts.

---

## 🧪 Passo 5 — Testar o Isolamento das Instâncias

1. Abra a **segunda instância** pelo executável dentro de `C:\WhatsTV2`;
2. Faça o **pareamento** do WhatsApp desejado;
3. Crie uma **lâmina de teste** e altere algo em um **layout**;
4. Abra a **primeira instância** (`C:\WhatsTV`) e confirme que **nada foi alterado nela** — bases e layouts devem estar independentes.

✅ **Pronto!** As duas instâncias estão rodando de forma independente na mesma máquina.

---

## ⚠️ Ponto de Atenção — Compartilhamento Indevido

Podem existir **outras configurações** além das duas principais que ainda apontem para a pasta original. O erro mais comum é:

> Você está executando a instância `WhatsTV2`, mas **alguma configuração interna ainda aponta para `C:\WhatsTV`**. O sistema **vai funcionar**, porém as duas instâncias estarão **compartilhando alguma informação** — ou seja, **não estarão completamente isoladas**.

**Como identificar:** alterações feitas em uma instância aparecem na outra (mesmas lâminas, mesmos downloads, mesmos layouts).

**Como corrigir:** revise os arquivos `.ini` da pasta `C:\WhatsTV2` procurando por **qualquer caminho que ainda contenha `C:\WhatsTV\`** e ajuste para `C:\WhatsTV2\`.

---

## 🧯 Solução de Problemas

| Problema | Possível Solução |
|---|---|
| A 2ª instância não abre | Confirme se a cópia foi completa e se o WhatsTV estava **fechado** durante a cópia |
| As instâncias compartilham lâminas/layouts | Revise os `.ini` procurando caminhos que ainda apontem para `C:\WhatsTV\` |
| Erro de banco de dados ao abrir | Confirme o caminho no `dbconfigwin.ini`: `C:\WhatsTV2\Base\WhatsTV.fdb` |
| Os layouts não aparecem na 2ª instância | Confirme o caminho da pasta de layouts no `WhatsTV.ini` |

Se o problema persistir, **entre em contato com nossa equipe de suporte**.

---

## 🚀 Próximos Passos

- 📖 [Como instalar o WhatsTV](Como-instalar-o-WhatsTV)
- 🔄 [Como atualizar o WhatsTV](Como-atualizar-o-WhatsTV)
- 🎨 [Como criar um Layout](Como-criar-um-Layout)
- 💬 [Falar com o suporte](#) <!-- adicionar link/canal de suporte -->

---

*Documentação mantida pela equipe **YouOn / WhatsTV**. Última atualização: Julho de 2026.*