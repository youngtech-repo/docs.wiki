# 🎬 Como Habilitar o Editor de Vídeos do WhatsTV

> Guia prático para habilitar o **Editor de Vídeos** (LosslessCut) no WhatsTV, copiando o arquivo de configuração para a pasta correta do usuário do Windows.

---

## 📋 Sumário

- [Visão Geral](#-visão-geral)
- [Antes de Começar](#-antes-de-começar)
- [Passo 1 — Identificar o Usuário Ativo na Máquina](#-passo-1--identificar-o-usuário-ativo-na-máquina)
- [Passo 2 — Exibir Itens Ocultos no Explorador de Arquivos](#-passo-2--exibir-itens-ocultos-no-explorador-de-arquivos)
- [Passo 3 — Acessar (ou Criar) a Pasta LosslessCut](#-passo-3--acessar-ou-criar-a-pasta-losslesscut)
- [Passo 4 — Copiar o Arquivo de Configuração](#-passo-4--copiar-o-arquivo-de-configuração)
- [Passo 5 — Testar o Editor de Vídeos](#-passo-5--testar-o-editor-de-vídeos)
- [Solução de Problemas](#-solução-de-problemas)
- [Próximos Passos](#-próximos-passos)

---

## 🔎 Visão Geral

O WhatsTV possui um **Editor de Vídeos** integrado, baseado no **LosslessCut**, que permite cortar e ajustar vídeos diretamente nas lâminas. Para que o editor funcione corretamente, é necessário copiar o arquivo de configuração **`config.json`** para a pasta de dados do **usuário ativo do Windows**.

**Tempo estimado:** 5 a 10 minutos.

---

## ✅ Antes de Começar

- Mantenha o **WhatsTV fechado** durante todo o procedimento;
- Tenha permissão para **criar pastas e copiar arquivos** na máquina.

---

## 👤 Passo 1 — Identificar o Usuário Ativo na Máquina

O arquivo de configuração precisa ser colocado na pasta do **usuário que está ativo** no Windows. Para descobrir qual é:

1. Pressione **`Ctrl + Alt + Del`** e clique em **"Gerenciador de Tarefas"**;
2. No **menu lateral esquerdo** do Gerenciador de Tarefas, clique no ícone de **Usuários**;
3. Verifique, na **primeira coluna**, o **nome do usuário ativo**;
4. **Anote esse nome** — ele será usado nos caminhos dos próximos passos.

> 💡 **Dica:** nos passos a seguir, sempre que aparecer `USUÁRIO ATIVO` no caminho, substitua pelo nome que você anotou. Exemplo: se o usuário for `TVLoja`, o caminho será `C:\Users\TVLoja\AppData\Roaming\LosslessCut`.

---

## 👁️ Passo 2 — Exibir Itens Ocultos no Explorador de Arquivos

A pasta **`AppData`** é **oculta por padrão** no Windows. Antes de navegar até ela, habilite a exibição de itens ocultos:

1. Abra o **Explorador de Arquivos** (`Win + E`);
2. Acesse as configurações de visualização e habilite a exibição de **itens ocultos**;
3. No **Windows 11**, o caminho é:
   - **Visualizar → Mostrar → Itens ocultos** ✔️

<img width="455" height="492" alt="image" src="https://github.com/user-attachments/assets/756d2315-e2c6-4a4d-9b17-f176192070a1" />

> 💡 **No Windows 10:** guia **Exibir → marque a caixa "Itens ocultos"**.

---

## 📁 Passo 3 — Acessar (ou Criar) a Pasta LosslessCut

1. No Explorador de Arquivos, navegue até:

```
C:\Users\USUÁRIO ATIVO\AppData\Roaming\LosslessCut
```

2. **Se a pasta `LosslessCut` não existir**, crie-a:
   - Dentro de `C:\Users\USUÁRIO ATIVO\AppData\Roaming`, clique com o **botão direito → Novo → Pasta**;
   - Nomeie exatamente como:

```
LosslessCut
```

> ⚠️ **Atenção:** o nome da pasta deve ser escrito **exatamente** assim, sem espaços — `LosslessCut`.

---

## 📄 Passo 4 — Copiar o Arquivo de Configuração

1. Navegue até a pasta do editor dentro da instalação do WhatsTV:

```
C:\WhatsTV\VideoCutter
```

2. Localize e **copie** (`Ctrl + C`) o arquivo:

```
config.json
```

3. Volte até a pasta do usuário e **cole** (`Ctrl + V`) o arquivo em:

```
C:\Users\USUÁRIO ATIVO\AppData\Roaming\LosslessCut
```

---

## 🧪 Passo 5 — Testar o Editor de Vídeos

1. Abra o **WhatsTV**;
2. Crie uma **lâmina de vídeo** para teste;
3. Dê um **duplo clique no vídeo**;
4. O **Editor de Vídeos** será executado automaticamente.

✅ **Pronto!** O Editor de Vídeos está habilitado e funcionando.

---

## 🧯 Solução de Problemas

| Problema | Possível Solução |
|---|---|
| Não encontro a pasta `AppData` | Habilite a exibição de **itens ocultos** *(veja o [Passo 2](#-passo-2--exibir-itens-ocultos-no-explorador-de-arquivos))* |
| O editor não abre no duplo clique | Confirme se o `config.json` foi colado na pasta do **usuário ativo correto** |
| Não encontro o arquivo `config.json` | Verifique a pasta `C:\WhatsTV\VideoCutter`; se não existir, atualize o WhatsTV *(veja: [Como atualizar o WhatsTV](Como-atualizar-o-WhatsTV))* |
| Existem vários usuários na máquina | Use o Gerenciador de Tarefas para confirmar qual está **ativo** e repita o procedimento para ele |

Se o problema persistir, **entre em contato com nossa equipe de suporte**.

---

## 🚀 Próximos Passos
 
- 📖 [Como instalar o WhatsTV](Como-instalar-o-WhatsTV)
- 🔄 [Como atualizar o WhatsTV](Como-atualizar-o-WhatsTV)
- 🖼️ [Como Instalar o Mural Interativo (MI)](Como-Instalar-o-Mural-Interativo-%28MI%29)
- 💬 [Falar com o suporte](#) <!-- adicionar link/canal de suporte -->

---

*Documentação mantida pela equipe **YouOn / WhatsTV**. Última atualização: Julho de 2026.*