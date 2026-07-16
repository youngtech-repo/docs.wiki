# 🎨 Como Criar um Layout

> Guia prático para **você, cliente WhatsTV**, criar um **novo layout personalizado** para a sua vitrine, usando suas próprias imagens e fundos animados. Basta seguir os passos abaixo, na ordem apresentada.

---

## 📋 Sumário

- [Visão Geral](#-visão-geral)
- [Antes de Começar](#-antes-de-começar)
- [Passo 1 — Copiar suas Imagens para a Pasta de Layouts](#-passo-1--copiar-suas-imagens-para-a-pasta-de-layouts)
- [Passo 2 — Duplicar um Layout Existente](#-passo-2--duplicar-um-layout-existente)
- [Passo 3 — Renomear o Novo Layout](#-passo-3--renomear-o-novo-layout)
- [Passo 4 — Copiar o Caminho do Fundo Animado](#-passo-4--copiar-o-caminho-do-fundo-animado)
- [Passo 5 — Editar o Arquivo do Layout](#-passo-5--editar-o-arquivo-do-layout)
- [Passo 6 — Abrir o Layout no WhatsTV e Ajustar](#-passo-6--abrir-o-layout-no-whatstv-e-ajustar)
- [Solução de Problemas](#-solução-de-problemas)
- [Próximos Passos](#-próximos-passos)

---

## 🔎 Visão Geral

O WhatsTV permite criar **layouts personalizados** para a vitrine, com as suas próprias imagens e **fundos animados**. O caminho mais simples é **duplicar um layout que já funciona** e apontá-lo para as suas novas imagens — assim você aproveita toda a estrutura pronta e altera apenas o visual.

O fluxo completo é:

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/8692935d-4eda-4f55-acdd-3b2d9497138c" />

**Tempo estimado:** 10 a 15 minutos.

---

## ✅ Antes de Começar

- Tenha uma **pasta com as imagens** (e/ou fundo animado) que serão usadas no novo layout;
- O WhatsTV deve estar **instalado e funcionando** *(veja: [Como instalar o WhatsTV](Como-instalar-o-WhatsTV))*;
- É recomendável **fechar o WhatsTV** durante a edição dos arquivos.

---

## 📂 Passo 1 — Copiar suas Imagens para a Pasta de Layouts

1. Localize no seu computador a **pasta com as imagens** que deseja usar no layout;
2. **Copie a pasta inteira** (`Ctrl + C`);
3. Cole-a (`Ctrl + V`) dentro da pasta de layouts do WhatsTV:

```
C:\WhatsTV\Layouts
```

---

## 📄 Passo 2 — Duplicar um Layout Existente

Em vez de criar um layout do zero, vamos **partir de um que já está pronto**:

1. Dentro de `C:\WhatsTV\Layouts`, localize o **arquivo de um layout existente** que funcione bem;
2. Selecione o arquivo e crie uma **cópia**:
   - `Ctrl + C` e depois `Ctrl + V` na mesma pasta;
   - Será criado um arquivo como `NomeDoLayout - Copia`.

---

## ✏️ Passo 3 — Renomear o Novo Layout

1. Clique com o **botão direito** sobre a cópia criada → **"Renomear"**;
2. Dê o **nome do novo layout** que está sendo criado
   *(ex.: `LayoutLojaVerao`)*.

> 💡 **Dica:** use um nome claro e sem caracteres especiais — esse será o nome exibido na lista de layouts do WhatsTV.

---

## 📋 Passo 4 — Copiar o Caminho do Fundo Animado

Agora vamos obter o **caminho completo** do arquivo de fundo que o novo layout usará:

1. Abra a pasta onde estão as suas imagens/**fundo animado**
   *(a que você colou em `C:\WhatsTV\Layouts` no Passo 1)*;
2. **Copie o nome do arquivo** do fundo animado
   *(clique no arquivo → `F2` → `Ctrl + C` → `Esc`)*;
3. Clique na **barra de endereço** do Explorador de Arquivos e **cole o nome do arquivo** ao final do diretório, formando o caminho completo;
4. **Copie a linha inteira do diretório** (`Ctrl + C`). O resultado será algo como:

```
C:\WhatsTV\Layouts\MinhasImagens\fundo-animado.mp4
```

---

## 📝 Passo 5 — Editar o Arquivo do Layout

1. Abra com o **Bloco de Notas** o arquivo do novo layout criado no [Passo 3](#-passo-3--renomear-o-novo-layout)
   *(botão direito sobre o arquivo → **"Abrir com" → "Bloco de Notas"**)*;
2. Localize a linha que define o fundo do layout;
3. **Cole o caminho completo** copiado no passo anterior **logo após o sinal `=`** da linha:

```ini
fundo=C:\WhatsTV\Layouts\MinhasImagens\fundo-animado.mp4
```

4. **Salve o arquivo** (`Ctrl + S`) e feche o Bloco de Notas.

> ⚠️ **Atenção:** cole o caminho **imediatamente após o `=`**, sem espaços extras, e não altere o texto que vem **antes** do sinal de igual.

---

## 🖥️ Passo 6 — Abrir o Layout no WhatsTV e Ajustar

1. Abra o **WhatsTV**;
2. Acesse a opção de **alteração dos layouts** e selecione o **novo layout** criado;
3. Se necessário, configure o **alinhamento de textos e imagens** para que tudo fique bem posicionado na tela;
4. Faça um **teste na vitrine** com uma lâmina.

✅ **Pronto!** Seu novo layout está criado e em funcionamento.

---

## 🧯 Solução de Problemas

| Problema | Possível Solução |
|---|---|
| O novo layout não aparece na lista | Confirme se o arquivo está diretamente em `C:\WhatsTV\Layouts` e reinicie o WhatsTV |
| O fundo animado não carrega | Verifique se o caminho colado após o `=` está **completo e correto**, sem espaços extras |
| O layout abre com o fundo antigo | Confirme se você editou o arquivo **da cópia renomeada**, e não o layout original |
| Textos/imagens desalinhados | Ajuste o alinhamento nas configurações do layout dentro do WhatsTV *(Passo 6)* |

Se o problema persistir após seguir todos os passos, **entre em contato com nossa equipe de suporte** — teremos prazer em ajudar.

---

## 🚀 Próximos Passos

- 🖼️ [Como Instalar o Mural Interativo (MI)](Como-Instalar-o-Mural-Interativo-%28MI%29)
- ⚡ [Como criar uma lâmina rapidamente](Como-criar-uma-l%C3%A2mina-rapidamente)
- 🖱️ [Como esconder o cursor do mouse na apresentação](Como-esconder-o-cursor-do-mouse-na-apresenta%C3%A7%C3%A3o-do-WhatsTV)
- 💬 [Falar com o suporte](#) <!-- adicionar link/canal de suporte -->

---

*Documentação mantida pela equipe **YouOn / WhatsTV**. Última atualização: Julho de 2026.*