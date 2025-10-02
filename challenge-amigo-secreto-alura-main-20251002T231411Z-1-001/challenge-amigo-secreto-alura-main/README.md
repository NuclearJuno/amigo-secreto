🎁 Amigo Secreto - Challenge Alura

Simples e Eficaz: Um Sorteador de Amigo Secreto construído com Lógica Pura!

Este projeto é a minha solução para o Challenge de Lógica de Programação da Alura. Trata-se de uma aplicação web minimalista e funcional, desenvolvida puramente com HTML, CSS e JavaScript, que tem como objetivo simular o sorteio de um "Amigo Secreto" (ou Amigo Oculto) de forma aleatória e justa.

O desenvolvimento reforçou conceitos fundamentais de lógica de programação, manipulação do DOM (Document Object Model) e boas práticas de estruturação de código.

✨ Funcionalidades

O sistema foi desenhado para ser intuitivo, permitindo aos usuários gerenciar a lista de participantes e realizar o sorteio com apenas alguns cliques.
Funcionalidade	Descrição
Cadastro de Participantes	Adiciona novos nomes à lista de forma dinâmica. O sistema realiza validação de campo para garantir que apenas nomes válidos sejam inseridos.
Exibição Dinâmica	A lista de amigos é atualizada em tempo real na interface, refletindo todos os nomes cadastrados.
Sorteio Aleatório	Utiliza funções de JavaScript puro (Math.random() e Math.floor()) para sortear um nome da lista de forma totalmente randômica.
Limpeza de Dados	Permite limpar a lista de participantes e o resultado do sorteio para iniciar uma nova rodada.

🚀 Como Usar

Navegue até a pasta do projeto:
Bash

    cd amigo-secreto-challenge-alura

    Abra o arquivo index.html no seu navegador de preferência.

Passos na Aplicação:

    Digite o nome de um amigo no campo de texto e clique em "Adicionar".

    Repita para todos os participantes do seu grupo.

    Quando a lista estiver completa, clique em "Sortear Amigo" para ver o resultado.

🛠️ Tecnologias Utilizadas

Este projeto foi construído utilizando as bases da web, focando em JavaScript puro para consolidar a lógica:

    HTML5: Estrutura semântica da página.

    CSS3: Estilização responsiva e moderna da interface.

    JavaScript (Puro): Responsável por toda a lógica do sistema (arrays, funções, validação, e manipulação do DOM).

📂 Estrutura do Projeto

A organização dos arquivos segue o padrão básico de desenvolvimento web:

amigo-secreto-challenge-alura/
├── index.html          # Estrutura principal da página
├── style.css           # Estilização da interface
├── app.js              # Toda a lógica do sistema (Adicionar, Sortear)
└── assets/             # Imagens e ícones