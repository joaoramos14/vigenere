# Cifra de Vigenère

Página interativa sobre a Cifra de Vigenère, desenvolvida para uma apresentação sobre algoritmos de criptografia na faculdade. Combina conteúdo explicativo com uma implementação funcional do algoritmo, direto no navegador.

## O que tem na página

- **História** — origem da cifra, por que ficou conhecida como "a cifra indecifrável" e como foi quebrada séculos depois
- **Importância** — por que a Cifra de Vigenère é mais segura que cifras de substituição simples, como a Cifra de César
- **Funcionamento** — explicação de como o deslocamento variável funciona, com exemplo prático e a Tabela de Vigenère ilustrada
- **Codificador/decodificador** — ferramenta funcional: digite uma palavra-chave e um texto, e a página codifica ou decodifica usando o algoritmo real

## Como funciona o algoritmo

Cada letra do texto é deslocada no alfabeto de acordo com a letra correspondente da palavra-chave (que se repete até cobrir todo o texto). Isso faz com que a mesma letra do texto original possa virar letras diferentes no texto cifrado, dependendo da posição — o que impede ataques por análise de frequência, comuns em cifras de substituição simples.

## Como rodar

Não tem build nem dependência. Só abrir o `index.html` no navegador.

## Tecnologias

HTML, CSS e JavaScript puro.
