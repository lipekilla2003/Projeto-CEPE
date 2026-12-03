# PPP · Módulo CEPE (protótipo v0.1)

# Protótipo clicável do Módulo CEPE (Projeto 2 do SGI), desenvolvido no Projeto Integrador de Sistemas Inteligentes III da Fatec "Shunji Nishimura" – Pompeia. O módulo gerencia o ciclo de vida de projetos de Ensino, # # # Pesquisa e Extensão: cadastro, atribuição de avaliador, parecer técnico e indicadores para a direção.

Versão: 0.1 (29/11/2026)
Vídeo de demonstração: https://drive.google.com/file/d/1eON3v7bzDV-FyBoRT84ynRfRPnx76tuU/view?usp=drive_link
Equipe

Renan Reis Lima, Silvia Munhoz Torquetto Alonso, Guilherme Salamoni da Silva e Luiz Felipe Scalco Orsi (responsável pelo envio). Docente: Ronaldo Fernandes Medeiros.

Como executar

Não há instalação nem servidor.

Baixe o arquivo prototipo_cepeV01.html (ou clone o repositório).
Abra o arquivo em um navegador atual (Chrome, Edge ou Firefox).

Se o repositório estiver publicado no GitHub Pages, basta abrir o endereço da página.

Fluxo principal para testar

Na tela de entrada, escolha um usuário de exemplo (não há senha):

Usuário	Perfil
Prof. Carlos Mendes	Proponente
Profa. Ana Souza	Proponente e Avaliadora (troca de perfil no topo)
Prof. Marcos Lima	Avaliador
Profa. Eloiza Capelocci	Coordenação da CEPE
Direção Executiva	Direção
Proponente: cadastrar um projeto (os campos são validados) e anexar a proposta (PDF ou DOCX, até 10 MB). O projeto nasce como Submetido.
Coordenação: atribuir um avaliador ao projeto. O status passa a Em análise. Escolher o próprio proponente como avaliador é bloqueado (conflito de interesse).
Avaliador: emitir o parecer (Aprovado, Com pendências ou Reprovado) com justificativa. O status é atualizado.
Direção: ver os indicadores por status e por tipo e as últimas movimentações.

Cada projeto tem um histórico de mudanças de status com autor e data/hora.

Simulações de erro

Os botões tracejados e o painel "Requisições simuladas" mostram o código HTTP que a API real deve devolver:

403: acesso a projeto de outro professor; parecer no próprio projeto.
422: transição de status inválida.
401: token expirado (botão "Expirar token" e depois qualquer ação).
O que é simulado (limitações)

Esta versão é um protótipo de front-end. Não existe back-end real.

Os dados são de exemplo e ficam apenas no navegador (localStorage). O botão "Restaurar dados de exemplo" volta ao estado inicial.
O login e o token JWT são simulados (no sistema real, virão do Projeto 1).
O anexo não é gravado, apenas o nome e o tamanho (no sistema real, o armazenamento será do Projeto 4).
Não há banco de dados, notificações por e-mail nem relatórios parciais/finais.
Tecnologias

HTML, CSS e JavaScript puros, em um único arquivo (index.html). Fontes IBM Plex via Google Fonts (com fonte alternativa do sistema se estiverem indisponíveis).

Próximos passos
Back-end em API REST documentada (Swagger), com PostgreSQL e MongoDB para auditoria.
Integração real com autenticação (Projeto 1) e armazenamento de arquivos (Projeto 4).
Relatórios parciais e finais com homologação pela coordenação.
Definir com a coordenação os status Com pendências e Reprovado no modelo oficial.
Uso

Trabalho acadêmico. Todos os dados exibidos são fictícios.
