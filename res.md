
1. Diferença entre .atividade.destaque e .atividade .destaque

• .atividade.destaque (sem espaço): Seleciona um único elemento que possui ambas as classes ao mesmo tempo (ex.: <div class="atividade destaque">).
• .atividade .destaque (com espaço): É um seletor de descendência. Ele seleciona um elemento com a classe .destaque que esteja dentro de outro elemento com a classe .atividade (como filho, neto, etc.).

2. Por que .atividade p alcança 9 elementos e .atividade > p alcança 6?

• .atividade p (descendente): Seleciona todos os parágrafos (<p>) que estão dentro de .atividade, em qualquer nível de profundidade (filhos diretos, netos dentro de outras <div>, <article>, etc.). No seu código, existem 9 parágrafos no total dentro desse bloco.
• .atividade > p (filho direto): O sinal > restringe a busca apenas aos parágrafos que são filhos diretos de .atividade (primeiro nível). Os outros 3 parágrafos estão dentro de tags intermediárias (são netos ou bisnetos) e, por isso, são ignorados.

3. Diferença entre + e ~ (e o que os elementos precisam ter em comum)

• O que precisam ter em comum: Ambos os seletores exigem que os elementos sejam irmãos (estejam no mesmo nível hierárquico, dentro do mesmo elemento pai) e que o elemento alvo venha depois do primeiro no código HTML.
• + (irmão adjacente): Seleciona apenas o primeiro elemento irmão que vem imediatamente após o elemento de referência.
• ~ (irmãos gerais): Seleciona todos os elementos irmãos que vêm depois do elemento de referência, mesmo que existam outras tags entre eles.

4. Em input:checked + span, qual elemento recebe a formatação?

Quem recebe o estilo é o <span> (especificamente, o <span> que está imediatamente após um <input> marcado). O input:checked serve apenas como condição de estado para ativar a regra no elemento vizinho.

5. Por que o aviso continua azul mesmo se .recado for movido para o final?

Isso acontece por causa da especificidade do CSS, e não da ordem das linhas.
A ordem no arquivo só desempata regras que têm o mesmo peso. Se o aviso continua azul, a regra que define a cor azul possui uma especificidade maior do que a classe simples .recado (por exemplo: usa um seletor de ID como #aviso, uma combinação de classes como .aviso.azul, uma tag junto à classe como div.azul, ou a propriedade !important). Como ela é mais específica, ela sempre vence, independentemente de estar no início ou no final do arquivo.
