# 💾 Instalação e Atualização Quando se Tem um Backup

> Guia prático para **você, cliente WhatsTV**, reinstalar o sistema após uma **formatação do computador** e **restaurar seus dados** (base e layouts) a partir de um backup. Basta seguir os passos abaixo, na ordem apresentada.

---

## 📋 Sumário

- [Visão Geral](#-visão-geral)
- [Quando Aplicar Este Procedimento](#-quando-aplicar-este-procedimento)
- [Antes de Começar](#-antes-de-começar)
- [Passo 1 — Verificar o Backup](#-passo-1--verificar-o-backup)
- [Passo 2 — Instalar o WhatsTV](#-passo-2--instalar-o-whatstv)
- [Passo 3 — Atualizar o Sistema](#-passo-3--atualizar-o-sistema)
- [Passo 4 — Localizar a Pasta de Backup](#-passo-4--localizar-a-pasta-de-backup)
- [Passo 5 — Restaurar as Pastas "Base" e "Layout"](#-passo-5--restaurar-as-pastas-base-e-layout)
- [Passo 6 — Testar o Sistema](#-passo-6--testar-o-sistema)
- [Solução de Problemas](#-solução-de-problemas)
- [Próximos Passos](#-próximos-passos)

---

## 🔎 Visão Geral

Após uma **formatação do computador**, é necessário reinstalar o WhatsTV do zero. A boa notícia: se você possui um **backup** da instalação anterior, é possível **recuperar toda a sua base e seus layouts personalizados**, sem precisar configurar tudo novamente.

O processo tem duas etapas principais:

1. **Instalar e atualizar** o WhatsTV normalmente;
2. **Restaurar o backup**, copiando as pastas **`Base`** e **`Layout`** para a nova instalação.

**Tempo estimado:** 15 a 20 minutos.

---

## 🎯 Quando Aplicar Este Procedimento

Utilize este guia quando:

- O computador foi **formatado** e o WhatsTV precisa ser reinstalado;
- Você está **trocando de computador** e quer levar seus dados para a nova máquina;
- Uma reinstalação foi necessária e existe um **backup** da instalação anterior.

> ⚠️ **Importante:** este procedimento **depende de um backup existente**. Se não houver backup das pastas `Base` e `Layout`, a instalação começará do zero e as configurações anteriores não poderão ser recuperadas.

---

## ✅ Antes de Começar

- Confirme que você tem acesso à **pasta de backup** (em HD externo, pendrive, nuvem ou outra pasta do computador);
- Tenha o **celular com WhatsApp** em mãos para o pareamento;
- Reserve alguns minutos em que a vitrine possa ficar **fora do ar**.

---

## 🔍 Passo 1 — Verificar o Backup

Antes de qualquer instalação, **confirme que o backup existe e está completo**:

1. Localize a pasta onde o backup foi salvo;
2. Verifique se dentro dela existem as duas pastas essenciais:

```
📁 Backup
 ├── 📁 Base
 └── 📁 Layout
```

3. Confirme que as pastas **não estão vazias**.

> 💡 **Dica:** encontrou as pastas? Ótimo, siga em frente. **Não encontrou?** Entre em contato com nossa equipe de suporte antes de continuar — podemos ajudar a verificar se há outra forma de recuperar seus dados.

---

## 📦 Passo 2 — Instalar o WhatsTV

Faça a instalação normalmente, como em uma máquina nova:

1. Acesse o site oficial: **https://www.youon.app/**;
2. Preencha o formulário e baixe o instalador **`WhatsTVInstaller.msi`**;
3. Execute o instalador e siga os passos até a conclusão.

📖 **Guia completo:** [Como instalar o WhatsTV](Como-instalar-o-WhatsTV)

> ⚠️ **Atenção:** ao abrir o WhatsTV pela primeira vez, **ainda não faça configurações personalizadas** — elas serão substituídas pelo backup nos próximos passos.

---

## 🔄 Passo 3 — Atualizar o Sistema

Com o WhatsTV instalado, atualize-o para a **versão mais recente**:

1. Acesse a página de releases: **https://whatstv.com.br/releases**;
2. Baixe o pacote mais atual da pasta `Insiders`;
3. Extraia e substitua os arquivos na pasta de instalação.

📖 **Guia completo:** [Como atualizar o WhatsTV](Como-atualizar-o-WhatsTV)

---

## 📂 Passo 4 — Localizar a Pasta de Backup

1. Conecte o dispositivo onde o backup está salvo (HD externo, pendrive) ou acesse a pasta na nuvem/computador;
2. Abra a pasta de backup no **Explorador de Arquivos**;
3. Confirme novamente a presença das pastas:

```
Base
Layout
```

---

## 🗂️ Passo 5 — Restaurar as Pastas "Base" e "Layout"

> ⚠️ **Antes de copiar:** feche o **WhatsTV** completamente (verifique também a bandeja do sistema, próxima ao relógio).

1. Na pasta de backup, selecione as pastas **`Base`** e **`Layout`**;
2. Copie-as com **`Ctrl + C`**;
3. Navegue até a pasta de instalação do WhatsTV:

```
C:\WhatsTV
```

4. Cole as pastas com **`Ctrl + V`**;
5. Se o Windows perguntar se deseja **substituir os arquivos existentes**, confirme em **"Substituir os arquivos no destino"** — isso garante que os seus dados do backup sejam aplicados.

---

## 🧪 Passo 6 — Testar o Sistema

1. Abra o **WhatsTV** pelo atalho da área de trabalho;
2. Faça o **pareamento do WhatsApp**:
   - No celular: **WhatsApp → Configurações → Dispositivos conectados → Conectar um dispositivo**;
   - Escaneie o **QR Code** exibido na tela;
3. Verifique se a sua **base** e os seus **layouts** foram restaurados corretamente;
4. Envie uma **mídia de teste** e confirme a exibição na vitrine.

✅ **Pronto!** WhatsTV reinstalado, atualizado e com todos os seus dados recuperados.

---

## 🧯 Solução de Problemas

| Problema | Possível Solução |
|---|---|
| Não encontro a pasta de backup | Verifique HDs externos, pendrives e pastas de nuvem; se não localizar, contate o suporte |
| Erro ao colar as pastas ("arquivo em uso") | Feche o WhatsTV completamente e tente novamente |
| Os layouts não apareceram após a restauração | Confirme se as pastas foram coladas em `C:\WhatsTV` e se a substituição foi confirmada |
| O WhatsTV não abre após a restauração | Repita a atualização do sistema e restaure o backup novamente |

Se o problema persistir, **entre em contato com nossa equipe de suporte** — teremos prazer em ajudar.

---

## 🚀 Próximos Passos

- 📖 [Como instalar o WhatsTV](Como-instalar-o-WhatsTV)
- 🔄 [Como atualizar o WhatsTV](Como-atualizar-o-WhatsTV)
- 🐢 [Lentidão no WhatsTV — Como resolver rapidamente](Lentid%C3%A3o-no-WhatsTv---Como-resolver-rapidamente)
- 💬 [Falar com o suporte](#) <!-- adicionar link/canal de suporte -->

---

*Documentação mantida pela equipe **YouOn / WhatsTV**. Última atualização: Julho de 2026.*