# Personalizador de tênis em 3D

[← Voltar ao portfólio](../README.md)

Protótipo para uma loja que pinta e personaliza tênis. O cliente monta o modelo em um tablet no balcão, vê o resultado em 3D e envia o pedido de orçamento pelo WhatsApp.

**Código:** privado · **Imagens:** versão de demonstração, sem a marca da loja

![Tênis em 3D com cada parte pintada de uma cor](../imagens/personalizador-cores.png)

## O problema

É difícil para o cliente imaginar como o tênis vai ficar e explicar o que quer. O personalizador transforma essa conversa em uma imagem com a lista de cores de cada parte.

## O que eu construí

- **Edição por parte:** cabedal, língua, cadarço, solado e outras partes podem ser pintados separadamente, com um toque no tênis ou na lista.
- **Cores e acabamentos:** paletas, roda de cores, estampas e acabamento fosco, brilhante ou metálico.
- **Nome ou número:** o cliente escolhe o ponto do tênis onde quer o texto.
- **Combinações prontas:** coleções por estilo, time e data comemorativa.
- **Envio pelo WhatsApp:** foto de vários ângulos e lista de cores por nome.
- **QR Code:** abre a mesma montagem no celular do cliente.
- **Modo quiosque:** tela cheia e botões adequados ao toque.

## Decisões técnicas

- **Estampas projetadas pela posição 3D:** a projeção triplanar evita as distorções causadas pelo mapeamento original de cada modelo.
- **Modelos por configuração:** cada tênis declara suas partes em um arquivo, então dá para incluir outro sem mudar o motor 3D.
- **Sem servidor:** a montagem vai codificada no próprio link, o que simplifica a hospedagem.
- **3D separado da interface:** um controlador cuida da cena em Three.js, e o React cuida dos painéis.

## Tecnologias

React 18, Three.js, Vite, JavaScript

---

Os modelos 3D são de terceiros. Nomes e símbolos de marcas pertencem aos seus titulares e aparecem apenas para demonstração. Este projeto não tem vínculo com elas.
