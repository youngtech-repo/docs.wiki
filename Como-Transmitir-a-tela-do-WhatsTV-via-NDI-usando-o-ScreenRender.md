Neste artigo, você aprenderá o passo a passo definitivo para configurar o aplicativo ScreenRender, permitindo gerar suas lâminas e conteúdos em um computador secundário e transmiti-los via rede local sem perda de qualidade.

# 🎯 Objetivo do Tutorial
Configurar o ScreenRender para capturar a tela de apresentação do WhatsTV e disponibilizá-la instantaneamente como um recurso NDI na rede local, pronto para ser capturado pela máquina de streaming principal.

# 🛠️ Passo a Passo de Configuração e Instalação

## 1. Download do Aplicativo

* Abra o seu navegador de internet e acesse o endereço oficial de lançamentos: 👉 [Clique aqui!](whatstv.com.br/releases)
* Navegue até a pasta chamada Tools e, dentro dela, localize e faça o download do arquivo compactado do Screen Render (arquivo .zip).

## 2. Organização dos Diretórios

Após concluir o download, mova o arquivo .zip para a pasta raiz do sistema de projeção no seu computador.

* Vá até o diretório C:\WHATSTV
* Crie uma nova pasta dentro dele chamada exatamente: ScreenRender
* Cole o arquivo .zip e descompacte os arquivos dentro desta nova pasta. Você pode deletar o arquivo compactado após a extração.

## 3. Registro de Componentes do Sistema (DLLs)

Dentro da pasta que você acabou de descompactar, haverá um arquivo com a extensão .bat (arquivo de lote executável do Windows). Ele é responsável por registrar as bibliotecas necessárias para o funcionamento do NDI.

* Clique duas vezes no arquivo .bat para executá-lo.
* ⚠️ Nota: Se o sistema apresentar alguma restrição, clique com o botão direito sobre o arquivo .bat e selecione "Executar como Administrador".
* Aguarde a tela preta do prompt de comando terminar o registro das DLLs e fechar.

## 4. Configuração Inicial do Screen Render

Agora, execute o arquivo principal do programa, o ScreenRender.exe. Ele iniciará com suas configurações padrão, mas precisamos aplicar os seguintes ajustes na primeira execução:

* **Video Device:** Garanta que a opção selecionada seja a captura da tela onde as lâminas serão exibidas.

<img width="440" height="144" alt="image" src="https://github.com/user-attachments/assets/239bdf70-634b-4d9f-8ac3-1dd6c5393c46" />

* **Input Format:** Defina o formato da maneira que achar melhor.

<img width="436" height="94" alt="image" src="https://github.com/user-attachments/assets/99a14cf3-4c1d-412d-9f0c-365db7908995" />


• **Iniciar o Dispositivo:** Clique na opção para iniciar o device de captura.

<img width="434" height="70" alt="image" src="https://github.com/user-attachments/assets/473eda78-380e-4dff-8cdd-d12541f9977c" />


• **Output Format:** Selecione a saída de vídeo (Output). A partir deste instante, um sinal de vídeo NDI estará disponível de forma limpa na sua rede local. 

<img width="439" height="186" alt="image" src="https://github.com/user-attachments/assets/902d0ec7-5932-44d4-8b9e-4c3917719f32" />

_**⚠️ Obs: Não esqueça de desmarcar em No Info a caixinha do Áudio, ela evita loops de áudio indesejados na hora da configuração.**_

# ⚡ Automatização e Operação no Dia a Dia

Uma das grandes vantagens do Screen Render é a retenção de memória. Uma vez que você tenha realizado e validado estas configurações pela primeira vez, elas ficarão salvas automaticamente. Se você fechar o programa e abri-lo novamente, ele iniciará a transmissão NDI de forma 100% automatizada.

**# Fluxo de Trabalho Prático:**

* Com o Screen Render configurado, você pode fechar ou minimizar a janela de ajustes — ele continuará rodando de forma invisível em segundo plano.
* Abra o WhatsTV e inicie a exibição de suas lâminas normalmente.
* Vá até a sua máquina de transmissão principal (onde roda o vMix), adicione uma nova entrada do tipo NDI e você verá a tela do WhatsTV disponível com todas as animações e transições em tempo real.

💡 Dica Pro (Versões Recentes): Nas versões mais atuais do WhatsTV, o processo ficou ainda mais simples. Há um atalho integrado dentro do próprio menu do WhatsTV. Ao clicar nele, o sistema abre o ScreenRender silenciosamente em segundo plano com todos os parâmetros ativados. Basta minimizar e focar na sua apresentação!

# 📝 Requisitos Técnicos

* Computadores conectados na mesma rede local via cabo (redes Wi-Fi podem apresentar perda de frames).
* Software receptor compatível com protocolo NDI (vMix, OBS Studio com plugin NDI, Wirecast, etc.).

***


_Artigo técnico desenvolvido para a comunidade de operadores de mídia e transmissão do WhatsTV._

