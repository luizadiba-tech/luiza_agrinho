# luiza_agrinho
# O que é a ILPF?
Integração Lavoura-Pecuária-Floresta (ILPF) é uma estratégia de produção que combina, na mesma área, culturas agrícolas (lavoura), animais (pecuária) e árvores (floresta), em rotação, consórcio ou sucessão.
# Qual objetivo desse site?
O objetivo deste site é informar e conscientizar sobre a Integração Lavoura-Pecuária-Floresta (ILPF). Ele foi desenvolvido para explicar, de forma clara e visual, como essa técnica permite produzir alimentos, carne e madeira na mesma área sem destruir o meio ambiente.

O site busca quebrar o mito de que é preciso escolher entre "produzir" ou "preservar", mostrando exemplos práticos, dados concretos e os três pilares do equilíbrio proporcionado pela ILPF.

# Como esse site funciona?
O site é uma página única (one-page) , estruturada em três blocos principais:
Cabeçalho: Apresenta o título e a definição resumida de ILPF.
Conteúdo principal: Três seções independentes que explicam vantagens, desafios e resultados da técnica.
Rodapé: Informações institucionais e contato do concurso.
O usuário rola a página para baixo e lê as informações em ordem natural, com imagens ilustrativas ajudando na compreensão.
# Como funciona os códigos?
# 1-HTML
O código HTML define o que aparece na página. As principais escolhas técnicas foram:

meta charset="UTF-8" Garante que acentos e caracteres especiais (como "ç" e "ã") apareçam corretamente.
meta name="viewport" ... user-scalable=yes" : Faz o site ficar bem ajustado em telas de celular, tablets e computadores. O usuário pode dar zoom se quiser (acessibilidade).
Tags semânticas: Usei header, main, footer e div class="card" para dar significado às partes da página (não é apenas uma "caixa genérica"). Isso ajuda mecanismos de busca e leitores de tela.
Estrutura de cards: Cada bloco com class="card" será estilizado como um cartão independente no CSS, o que deixa o layout moderno e organizado.
# 2-CSS
O CSS está em um arquivo separado chamado style.css (linkado no head). Ele é responsável por:
Definir cores, fontes, margens dos textos.
Organizar os cards em colunas (layout responsivo).
Deixar o site bonito e adequado ao tema natureza/sustentabilidade (provavelmente com tons verdes, espaçamento confortável).
# 4-index.html
É o ponto de entrada padrão de qualquer site. Quando alguém acessa seu site no GitHub Pages (ex: seuusuario.github.io/nomedoprojeto), o navegador procura automaticamente por um arquivo chamado index.html e o carrega primeiro.
Sem ele, o visitante veria uma lista de pastas em vez do seu site bonito.
Organização: Ele funciona como o "esqueleto" da página, enquanto o style.css é a "pele" (aparência) e o script.js é os "músculos" (movimento/interação).
# 5-LICENSE
O arquivo LICENSE é um documento textual que define os termos legais de uso, cópia e distribuição do seu projeto no GitHub. Ele é importante porque:
Protege você: Deixa claro que você é o autor original do conteúdo.
Protege quem usa: Outras pessoas sabem o que podem ou não fazer com seu código e texto.
Dá credibilidade: Projetos com licença são vistos como mais sérios e profissionais.
