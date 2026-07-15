# 📱 Como Utilizar o Controle Remoto Android

> Guia prático para controlar a apresentação do **WhatsTV** à distância usando um **tablet ou celular Android** com o aplicativo **YouOn Controller**.

---

## 📋 Sumário

- [Visão Geral](#-visão-geral)
- [Requisitos](#-requisitos)
- [Passo 1 — Instalar o App YouOn Controller](#-passo-1--instalar-o-app-youon-controller)
- [Passo 2 — Descobrir o IP do Computador do WhatsTV](#-passo-2--descobrir-o-ip-do-computador-do-whatstv)
- [Passo 3 — Configurar a Conexão no App](#-passo-3--configurar-a-conexão-no-app)
- [Passo 4 — Conectar e Controlar](#-passo-4--conectar-e-controlar)
- [Solução de Problemas](#-solução-de-problemas)
- [Próximos Passos](#-próximos-passos)

---

## 🔎 Visão Geral

O **YouOn Controller** é o aplicativo Android que transforma seu tablet ou celular em um **controle remoto do WhatsTV**, permitindo comandar a apresentação sem precisar estar em frente ao computador.

A conexão é feita pela **rede local**: o app se comunica diretamente com o computador onde o WhatsTV está instalado.

**Tempo estimado:** 5 minutos.

---

## ✅ Requisitos

- **Tablet ou celular Android** com acesso à internet para baixar o app;
- Computador com o **WhatsTV instalado e em execução**;
- Tablet/celular e computador conectados à **mesma rede** (Wi-Fi/rede local);
- A **apresentação do WhatsTV deve estar rodando** no computador.

> ⚠️ **Importante:** se o dispositivo Android e o computador estiverem em redes diferentes, a conexão não funcionará.

---

## 📥 Passo 1 — Instalar o App YouOn Controller

1. No tablet ou celular Android, abra a **loja de aplicativos**;
2. Pesquise por:

```
YouOn Controller
```

3. Baixe e instale o aplicativo;
4. Ao concluir, abra o app.

---

## 🌐 Passo 2 — Descobrir o IP do Computador do WhatsTV

Para conectar, você precisará do **endereço IP** do computador onde o WhatsTV está rodando:

1. No computador, pressione **`Win + R`**, digite `cmd` e pressione **Enter**;
2. No terminal que abrir, digite o comando:

```cmd
ipconfig
```

3. Localize a linha **"Endereço IPv4"** — o IP terá um formato semelhante a:

```
192.168.0.105
```

4. **Anote esse endereço**, ele será usado no próximo passo.

> 💡 **Dica:** o IP pode mudar quando o computador é reiniciado. Se a conexão parar de funcionar futuramente, repita este passo para conferir o IP atual.

---

## ⚙️ Passo 3 — Configurar a Conexão no App

Abra o **YouOn Controller** e preencha os dados de conexão:

| Campo | Valor |
|---|---|
| **IP** | O endereço IPv4 anotado no passo anterior (ex.: `192.168.0.105`) |
| **Porta** | `801` |
| **Senha** | `1234` |

---

## 🎮 Passo 4 — Conectar e Controlar

1. Confirme os dados e **conecte**;
2. Verifique se a **apresentação do WhatsTV está rodando** no computador;
3. Pronto! O tablet/celular já está controlando o WhatsTV remotamente.

✅ **Tudo funcionando!** Agora você pode comandar a apresentação de qualquer lugar do ambiente.

---

## 🧯 Solução de Problemas

| Problema | Possível Solução |
|---|---|
| O app não conecta | Confirme se o tablet e o computador estão na **mesma rede Wi-Fi/local** |
| Conexão recusada | Verifique se o **WhatsTV está aberto** e com a apresentação em execução |
| O IP não funciona mais | O IP pode ter mudado após reiniciar o PC — repita o [Passo 2](#-passo-2--descobrir-o-ip-do-computador-do-whatstv) |
| Erro de senha | Confirme a senha `1234` e a porta `801` |
| Firewall bloqueando | Libere a porta `801` no firewall do Windows ou crie uma exceção para o WhatsTV |

Se o problema persistir, **entre em contato com nossa equipe de suporte**.

---

## 🚀 Próximos Passos

- 📖 [Como instalar o WhatsTV](Como-instalar-o-WhatsTV)
- 🔄 [Como atualizar o WhatsTV](Como-atualizar-o-WhatsTV)
- ⚠️ [Problemas que podem afetar no funcionamento do WhatsTV](Problemas-que-podem-afetar-no-funcionamento-do-WhatsTV)
- 💬 [Falar com o suporte](#) <!-- adicionar link/canal de suporte -->

---

*Documentação mantida pela equipe **YouOn / WhatsTV**. Última atualização: Julho de 2026.*