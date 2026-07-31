# 📊 Como Alterar o Fundo da Enquete

> Guia prático para **você, operador do WhatsTV (versão Desktop)**, personalizar o **fundo das enquetes** — com imagem fixa ou vídeo animado — usando um layout dedicado e uma etiqueta exclusiva para enquetes.

---

## 📋 Sumário

- [Visão Geral](#-visão-geral)
- [Antes de Começar](#-antes-de-começar)
- [Passo 1 — Duplicar o Layout Principal](#-passo-1--duplicar-o-layout-principal)
- [Passo 2 — Alterar o Fundo do Novo Layout](#-passo-2--alterar-o-fundo-do-novo-layout)
- [Passo 3 — Criar a Etiqueta "Enquete"](#-passo-3--criar-a-etiqueta-enquete)
- [Passo 4 — Usar na Apresentação](#-passo-4--usar-na-apresentação)
- [Extra — Alterar a Cor da Fonte da Enquete](#-extra--alterar-a-cor-da-fonte-da-enquete)
- [Solução de Problemas](#-solução-de-problemas)
- [Próximos Passos](#-próximos-passos)

---

## 🔎 Visão Geral

A versão **Desktop** do WhatsTV **não possui uma forma direta** de alterar o fundo exibido nas enquetes. A solução é criar um **layout dedicado para enquetes** — duplicando o layout principal e trocando apenas o fundo — e vinculá-lo a uma **etiqueta exclusiva**.

O truque funciona assim:

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/a450d5a2-2545-4438-90b1-b495c275a829" />


- Na etiqueta **Geral** → o programa usa o **layout original**;
- Na etiqueta **Enquete** → o programa usa o **novo layout com o fundo personalizado**.

> 💡 **Bom saber:** o fundo pode ser tanto uma **imagem fixa** quanto um **vídeo/fundo animado**.

**Tempo estimado:** 5 a 10 minutos.

---

## ✅ Antes de Começar

- Tenha a **imagem ou o fundo animado** da enquete salvo no computador;
- Identifique o **layout principal** do seu programa
  *(nos exemplos deste guia, usaremos "Balanço Geral V2")*.

---

## 📄 Passo 1 — Duplicar o Layout Principal

1. No WhatsTV, clique em **"Alterar layout de exibição"**;
2. **Selecione o layout principal** do seu programa
   *(ex.: `Balanço Geral V2`)*;
3. Clique na **opção azul "Duplicar"**;
4. Nomeie a cópia com o nome do layout + **hífen + Enquete**:

```
Balanço Geral - Enquete
```

> 💡 **Padrão de nomenclatura:** mantenha sempre o formato `NomeDoLayout - Enquete`. Assim você terá o layout **original** (usado no dia a dia) e o layout **de enquete**, fácil de identificar na lista.

---

## 🖼️ Passo 2 — Alterar o Fundo do Novo Layout

1. Com o novo layout **selecionado**, clique no **botão verde de edição**;
2. Logo na primeira opção, clique em **"Alterar fundo"**;
3. **Escolha a imagem** ou o **fundo animado** que deseja exibir nas enquetes;
4. Clique em **"Salvar"**.

---

## 🏷️ Passo 3 — Criar a Etiqueta "Enquete"

Agora vamos criar uma **etiqueta exclusiva** que aciona o novo layout. Na área de **lâminas**:

1. Clique na **engrenagem** <img width="366" height="79" alt="Captura de tela 2026-07-31 142707" src="https://github.com/user-attachments/assets/c182d5e7-bce6-4a66-a413-78646b1ebc36" />
— será aberta a janela **"Edição de Etiqueta"**
   *(provavelmente você verá apenas a etiqueta "Geral", ou ela e mais algumas)*;
2. Na parte inferior, clique em **"Inserir"**;
3. Na pequena janela que abrir, digite o nome:

```
Enquete
```

4. **Selecione uma cor** para a etiqueta (ex.: verde);
5. No **campo em branco** ao lado, clique e **selecione o layout `- Enquete`** criado nos passos anteriores;
6. Clique em **"Fechar"**.

> ✅ **Como funciona a partir de agora:** na etiqueta **Geral**, o programa exibe o layout **original**; ao clicar na etiqueta **Enquete**, ele muda para o **novo layout** com o fundo personalizado.

---

## ▶️ Passo 4 — Usar na Apresentação

1. Dê o **Play** na apresentação — na etiqueta **Geral**, o fundo exibido é o **padrão** do programa;
2. Clique na etiqueta **Enquete** — o fundo muda para a **imagem personalizada**;
3. Crie a enquete normalmente
   *(ex.: "Sobre o aumento de salários dos vereadores: você concorda ou discorda?")*;
4. Durante a exibição, use a tecla **`ESPAÇO`**:
   - **1º espaço** → avança para o **próximo passo** da enquete;
   - **2º espaço** → exibe o **resultado**;
5. Ao **encerrar a enquete**, volte para a etiqueta **Geral** e dê o Play — a apresentação retorna ao **fundo padrão** do programa.

✅ **Pronto!** Suas enquetes agora têm um fundo exclusivo e personalizado.

---

## 🎨 Extra — Alterar a Cor da Fonte da Enquete

Se a cor padrão da fonte (ex.: azul) não combinar com o novo fundo:

1. Abra o **editor de layout** e clique no **layout vinculado à etiqueta** de enquete;
2. Quando abrir o **Wizard** (janela de funcionalidades), localize a opção **"Cor Fonte"**;
3. Altere para a cor desejada (ex.: **branco**);
4. Clique em **"Salvar"**;
5. Dê o **Play** — a enquete será exibida com a nova configuração.

---

## 🧯 Solução de Problemas

| Problema | Possível Solução |
|---|---|
| A etiqueta Enquete não muda o fundo | Confirme se o **layout `- Enquete`** foi vinculado à etiqueta no campo em branco *(Passo 3)* |
| O fundo mudou no Geral também | Verifique se você alterou o fundo do layout **duplicado**, e não do original |
| A fonte ficou ilegível sobre o novo fundo | Altere a **Cor Fonte** *(veja a seção [Extra](#-extra--alterar-a-cor-da-fonte-da-enquete))* |
| Não encontro o botão Duplicar | Confirme se **selecionou a linha do layout** antes — o botão azul aparece com o layout selecionado |

Se o problema persistir, **entre em contato com nossa equipe de suporte** — teremos prazer em ajudar.

---

## 🚀 Próximos Passos

- 🖼️ [Como alterar o fundo de um layout](Como-alterar-o-fundo-de-um-layout)
- 🎨 [Como criar um Layout](Como-criar-um-Layout)
- ⌨️ [Lista de comandos de apresentação](Lista-de-comandos-de-apresenta%C3%A7%C3%A3o)
- 💬 [Falar com o suporte](#) <!-- adicionar link/canal de suporte -->

---

*Documentação mantida pela equipe **YouOn / WhatsTV**. Última atualização: Julho de 2026.*