# ⚠️ Problemas que Podem Afetar o Funcionamento do WhatsTV

> Guia de diagnóstico e resolução dos **problemas mais comuns** que impedem o funcionamento correto do WhatsTV — antivírus, falhas na atualização da base e bloqueios de licença por firewall.

---

## 📋 Sumário

- [Visão Geral](#-visão-geral)
- [Problema 1 — Bloqueio por Antivírus](#-problema-1--bloqueio-por-antivírus)
  - [Sintoma 1.1 — O WhatsTV não executa](#sintoma-11--o-whatstv-não-executa)
  - [Sintoma 1.2 — O whatstv.exe é excluído da pasta](#sintoma-12--o-whatstvexe-é-excluído-da-pasta)
- [Problema 2 — UpdateDatabase Não Atualiza a Base](#-problema-2--updatedatabase-não-atualiza-a-base)
- [Problema 3 — Falha no Download da Licença](#-problema-3--falha-no-download-da-licença)
- [Tabela-Resumo de Diagnóstico](#-tabela-resumo-de-diagnóstico)
- [Próximos Passos](#-próximos-passos)

---

## 🔎 Visão Geral

Alguns fatores externos ao WhatsTV — como **antivírus**, **firewall** e **restrições de rede** — podem interferir diretamente no funcionamento do sistema. Este artigo reúne os **três problemas mais recorrentes**, seus sintomas e o passo a passo para resolvê-los.

Para cada problema, siga a estrutura: **identifique o sintoma → aplique a solução → teste**.

---

## 🛡️ Problema 1 — Bloqueio por Antivírus

O **antivírus é uma das maiores causas de problemas** no WhatsTV. Soluções modernas de segurança — como o **CrowdStrike**, que utiliza **inteligência artificial** para monitorar e bloquear ameaças em tempo real — podem interpretar o WhatsTV como um comportamento suspeito e **impedir sua execução ou até excluir seus arquivos**.

### Sintoma 1.1 — O WhatsTV não executa

O sistema não abre ao clicar no atalho, sem apresentar mensagem de erro clara.

**Solução:**

1. **Desative temporariamente o antivírus**;
2. Tente executar o WhatsTV novamente;
3. Se o sistema abrir normalmente, o antivírus é a causa. Nesse caso:
   - **Reative o antivírus** (não o deixe permanentemente desativado);
   - Solicite ao responsável pela segurança/TI a criação de uma **regra de exceção** para que o antivírus **não monitore** a pasta:

```
C:\WhatsTV
```

> 💡 **Dica:** a regra de exceção é a solução definitiva. Manter o antivírus desativado **não é recomendado** e deixa o computador vulnerável.

### Sintoma 1.2 — O whatstv.exe é excluído da pasta

O antivírus identifica o executável como ameaça e o **remove automaticamente** da pasta de instalação.

**Solução:**

1. Verifique se o arquivo `whatstv.exe` existe na pasta `C:\WhatsTV`;
2. Se ele foi excluído, **descompacte novamente o `.zip` de atualização** na pasta de instalação *(veja: [Como atualizar o WhatsTV](Como-atualizar-o-WhatsTV))*;
3. Em seguida, aplique a **regra de exceção** descrita no [Sintoma 1.1](#sintoma-11--o-whatstv-não-executa) — sem a exceção, o antivírus poderá excluir o arquivo novamente.

---

## 🗄️ Problema 2 — UpdateDatabase Não Atualiza a Base

Em alguns casos, o processo de **UpdateDatabase** falha e a base de dados do sistema não é atualizada corretamente.

### Sintoma

- **Botões essenciais não aparecem** na interface, como **Play** e **Captura**.

### Solução

1. Baixe o arquivo dentro da pasta **[Instalador](https://drive.google.com/file/d/10AiLtRlVQRK0c3_8aDE8msxZwsatfLT0/view?usp=drive_link)** no Drive:

```
WhatsTV.fdb
```

2. Navegue até a pasta da base de dados na instalação local:

```
C:\WhatsTV\Base
```

3. **Renomeie o arquivo atual** antes de substituí-lo (ex.: `WhatsTV.fdb` → `WhatsTV_old.fdb`) — isso preserva uma cópia de segurança;
4. **Cole o novo arquivo** `WhatsTV.fdb` baixado na pasta `Base`;
5. Abra o WhatsTV e verifique se os botões **Play** e **Captura** voltaram a aparecer.

> ⚠️ **Importante:** nunca exclua o arquivo antigo diretamente — renomeá-lo garante que você possa reverter, caso necessário.

---

## 🔒 Problema 3 — Falha no Download da Licença

Quando algo no computador ou na rede **impede o download da licença do cliente**, partes da interface deixam de ser carregadas.

### Sintoma

- A **área lateral direita de captura não aparece**, assim como os botões de **etiquetas** e **seguras**.

### Solução

Siga a ordem de testes abaixo, **um item por vez**, verificando o resultado a cada etapa:

1. **Desabilite o antivírus** e teste — se resolver, aplique a regra de exceção do [Problema 1](#-problema-1--bloqueio-por-antivírus);
2. **Desabilite o firewall do Windows** e teste;
3. Se o problema persistir, pode existir um **firewall na rede interna** (comum em ambientes corporativos). Nesse caso, solicite ao responsável pela rede/TI a **liberação do domínio** abaixo no firewall:

```
whatstv.herokuapp.com
```

> 💡 **Dica:** após qualquer teste com antivírus ou firewall desabilitado, **reative-os** em seguida. A solução definitiva é sempre a **regra de exceção** ou a **liberação do domínio**, nunca a desativação permanente.

---

## 📊 Tabela-Resumo de Diagnóstico

| Sintoma | Causa Provável | Solução |
|---|---|---|
| WhatsTV não executa | Antivírus bloqueando | Regra de exceção para `C:\WhatsTV` |
| `whatstv.exe` sumiu da pasta | Antivírus excluiu o arquivo | Descompactar o `.zip` novamente + regra de exceção |
| Botões **Play** e **Captura** não aparecem | Base de dados desatualizada | Substituir o `WhatsTV.fdb` na pasta `Base` |
| Área lateral de captura, etiquetas e seguras não aparecem | Bloqueio no download da licença | Exceção no antivírus/firewall + liberar `whatstv.herokuapp.com` |

Se nenhuma das soluções resolver, **entre em contato com nossa equipe de suporte**.

---

## 🚀 Próximos Passos

- 📖 [Como instalar o WhatsTV](Como-instalar-o-WhatsTV)
- 🔄 [Como atualizar o WhatsTV](Como-atualizar-o-WhatsTV)
- 🐢 [Lentidão no WhatsTV — Como resolver rapidamente](Lentid%C3%A3o-no-WhatsTv---Como-resolver-rapidamente)
- 💾 [Instalação e atualização quando se tem um backup](Instala%C3%A7%C3%A3o-e-atualiza%C3%A7%C3%A3o-quando-se-tem-um-backup)
- 💬 [Falar com o suporte](#) <!-- adicionar link/canal de suporte -->

---

*Documentação mantida pela equipe **YouOn / WhatsTV**. Última atualização: Julho de 2026.*