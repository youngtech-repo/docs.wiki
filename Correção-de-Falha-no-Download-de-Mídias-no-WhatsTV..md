**## Visão Geral**

Durante a análise do ambiente do **WhatsTV**, foi identificado um problema que impedia a exibição correta das lâminas de apresentação utilizadas nas transmissões. O incidente afetava diretamente a renderização de conteúdos multimídia, comprometendo a experiência dos usuários e a continuidade das apresentações.

---

**## Sintoma do Problema**

Os seguintes comportamentos foram observados:

* Imagens não eram carregadas na apresentação;
* Vídeos permaneciam em tela preta ou não iniciavam;
* Algumas mídias ficavam em estado de carregamento infinito;
* Falhas intermitentes na sincronização dos arquivos baixados.

---

**## Causa Identificada**

Após a análise técnica, constatou-se que o problema estava relacionado ao processo de download das mídias utilizadas pelo sistema.

Os arquivos de:

* 🖼️ Imagens
* 🎬 Vídeos

não estavam sendo baixados corretamente para o diretório local configurado pelo aplicativo. Como consequência, o WhatsTV não conseguia localizar os arquivos necessários para realizar a exibição das lâminas durante as transmissões.

Além disso, foram identificadas inconsistências nas configurações de diretório e possíveis conflitos causados por arquivos temporários armazenados em cache.

---

**# Procedimento de Correção**

## Atualização do Aplicativo

Foi realizada a atualização do WhatsTV para a versão mais recente disponível na pasta **Insiders** (https://whatstv.com.br/releases).

**### Objetivo**

Garantir a aplicação das correções disponibilizadas pela equipe de desenvolvimento, incluindo melhorias relacionadas ao mecanismo de download de mídias.

**### Procedimento**

1. Encerrar completamente o WhatsTV.
2. Acessar a pasta: https://whatstv.com.br/releases
3. Baixar o pacote mais atual - Começa com WhatsTV - 804 15.04.2026.zip, onde 804 é o número de versão e 15.04.2026 é a data de liberação.
4. Descompactar o pacote na pasta c:\WhatsTV - clicando no botão direito na pasta
extrair para: c:\WhatsTv
5. Abra a pasta, Copie os arquivos extraídos dê Ctrl + A, Ctrl + C.
6. Cole-os (Ctrl + V) na pasta de instalação do WhatsTV.
Obs: Quando o sistema perguntar se deseja substituir os arquivos existentes, confirme a substituição para garantir que a atualização seja aplicada corretamente.
7. Iniciar o aplicativo.

---

**## Verificação e Correção do Diretório de Download**

Foi identificado que o diretório de armazenamento das mídias precisava estar configurado corretamente tanto no navegador interno quanto nas configurações do aplicativo.

### Diretório Padrão

C:\Whatstv\Download

### Procedimento

1. Acessar as configurações do WhatsTV clicando no ícone da engrenagem azul, localizada no canto superior direito.
<img width="294" height="95" alt="image" src="https://github.com/user-attachments/assets/809633e9-e8d8-4238-bb2d-7094d6e381b0" />
 
2. Digite a palavra “Download” no campo “Busca uma configuração” e dê um Enter. 
<img width="609" height="81" alt="image" src="https://github.com/user-attachments/assets/a85376e0-0251-4f25-820d-177c4c467acb" />

2. Verificar o caminho da pasta de downloads em “Sistema > PastaDownload:” 
<img width="574" height="71" alt="image" src="https://github.com/user-attachments/assets/18c561ff-ebd5-4bd1-b6cb-84ffd338acc1" />

3. Confirmar se o diretório está configurado dentro do navegador do aplicativo clicando com o botão direito do mouse sobre a "seta dupla" no canto superior esquerdo. 
<img width="330" height="83" alt="image" src="https://github.com/user-attachments/assets/6e75ba2d-00e1-4dbd-aea2-a392e5fc2030" />

<img width="388" height="106" alt="image" src="https://github.com/user-attachments/assets/6a2c7dd8-9ccc-40ce-93bd-27d0e804fb0c" />

4. Reiniciar o WhatsTV.

****## Resultado****

Após a execução dos procedimentos descritos acima:

* Mídias passaram a ser baixadas corretamente;
* Imagens foram exibidas normalmente;
* Vídeos voltaram a reproduzir sem falhas;
* Lâminas foram restauradas com sucesso.

---

****# Status Final****

**Problema resolvido com sucesso.**

O WhatsTV voltou a realizar o download e a exibição das mídias normalmente, restabelecendo o funcionamento correto das apresentações e transmissões.

**Status:** ✅ Resolvido

**Impacto:** Baixo após correção

**Data da Correção:** Junho/2026

**Responsável:** Equipe de Suporte Técnico

