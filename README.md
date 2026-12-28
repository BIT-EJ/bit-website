Este é o repositório do website da BIT. O projeto utiliza **HTML, CSS, JS e Node.js**.

## ❖ Processo Seletivo

As informações referentes ao processo seletivo estão em: `pages/processo-seletivo.html`.

A página possui duas versões do conteúdo no mesmo arquivo HTML: uma para quando o processo seletivo está encerrado e outra para quando está aberto.

### Quando o processo seletivo estiver aberto:
1. Comente a parte do código que diz respeito a **"inscrições encerradas"**.
2. Descomente a parte do código que diz respeito a **"inscrições abertas"**.

### Quando o processo seletivo estiver encerrado:
1. Comente a parte do código que diz respeito a **"inscrições abertas"**.
2. Descomente a parte do código que diz respeito a **"inscrições encerradas"**.

> **Nota:** Dessa forma, basta alternar os comentários no arquivo `processo-seletivo.html` conforme o status atual do processo seletivo.

## ❖ Blog

Para adicionar um novo artigo ao blog do site:

1. Adicione o arquivo HTML do artigo dentro da pasta `/pages/blog`.
2. Altere o arquivo `/pages/blog/lista.json`, adicionando **no início do JSON** um novo item contendo exatamente as mesmas informações presentes no HTML já adicionado.
3. Confira se o campo `"slang"` do item adicionado em `lista.json` é exatamente igual ao nome do arquivo HTML adicionado na pasta `blog`..