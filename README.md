# Demonstração Multimodal — PLN e sua relação com o ser humano

Equipe 5 · Aprendizagem de Máquina · Fatec Osasco · 2026
Karine Fernandes e Sarah Quinteiro

Modelo que analisa a mesma frase de dois jeitos — lendo só o texto e combinando
texto com voz — para mostrar que a ironia não está nas palavras.

O texto é pontuado por um léxico de pesos positivos e negativos. A voz gera um
índice de ironia a partir de três pistas de prosódia: variação de tom,
alongamento de vogal e pausa antes da frase. Se esse índice passa do limiar e o
texto foi classificado como positivo, o sistema entende que os canais se
contradizem e inverte o resultado.

## Como usar

Abra o `index.html` no navegador, ou acesse a versão publicada no GitHub Pages.
Não há dependências nem instalação: é um único arquivo HTML.

Os quatro botões de caso reproduzem a demonstração da apresentação. O segundo
caso usa exatamente o mesmo texto do primeiro, mudando apenas como a frase foi
dita.
