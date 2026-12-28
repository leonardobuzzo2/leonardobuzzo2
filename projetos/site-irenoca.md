# Site da Irenoca Demillus

[← Voltar ao portfólio](../README.md)

Site e vitrine digital de uma revendedora independente de moda íntima em São Paulo. A cliente descobre o tamanho, escolhe as peças e envia o pedido pelo WhatsApp.

**[Acessar o site](https://irenoca-demillus.vercel.app/)** · **[Ver o código](https://github.com/leonardobuzzo2/irenoca-demillus)**

![Calculadora de tamanho com medidas de exemplo](../imagens/irenoca-tamanho.png)

## O problema

A loja atende pelo WhatsApp. Sem uma vitrine, a cliente precisava perguntar sobre modelos, cores e tamanhos antes de montar o pedido.

## O que eu construí

- **Calculadora de tamanho:** compara as medidas com a tabela do fabricante e explica o resultado.
- **Quiz de recomendação:** sugere peças a partir de duas perguntas.
- **Galeria:** filtros por categoria, troca de cor na foto e visualização da peça por vários lados.
- **Sacolinha:** reúne peças, cores, tamanhos e quantidades em uma mensagem pronta para o WhatsApp.
- **Revista digital:** o catálogo em PDF pode ser folheado dentro do site.

![Primeira pergunta do quiz de recomendação](../imagens/irenoca-quiz.png)

## Decisões técnicas

- **Pedido pelo WhatsApp:** mantém o atendimento que a loja já usa, sem exigir cadastro ou pagamento online.
- **Medidas no aparelho:** o tamanho fica salvo no navegador e já aparece marcado na escolha das peças.
- **PDF por partes:** as páginas da revista são carregadas conforme a leitura, porque os arquivos são grandes.
- **Acessibilidade:** as janelas funcionam pelo teclado, e as animações respeitam a preferência por menos movimento.

## Tecnologias

React 19, TypeScript, Vite, CSS Modules, PDF.js, Vercel

---

A Irenoca é uma revendedora independente. DeMillus é marca de sua titular.
