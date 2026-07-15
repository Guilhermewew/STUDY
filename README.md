# 🚀 Anti-Freeze System ❄️



## 📝 Descrição
O Studyhub centraliza tudo que um aluno de ADS precisa para organizar os estudos em uma única página, sem backend: todo o estado é salvo no localStorage do navegador. O app combina elementos de produtividade (Pomodoro, cronograma semanal) com gamificação (XP, níveis, streak de dias estudados) e um agente de IA opcional via API da Groq, usado para gerar explicações, sugestões de cronograma e questões de quiz.

✨ Funcionalidades


📊 Dashboard — visão geral com XP, nível, streak de estudos e atalhos rápidos.
📚 Disciplinas — cadastro de matérias do curso com tópicos e progresso individual.
🗓️ Cronograma — planejamento semanal de estudos, com sugestão automática via IA.
🧠 Flashcards — cartões de estudo com efeito de flip (frente/verso).
📝 Anotações — bloco de notas por disciplina/tópico.
❓ Quiz — questões geradas (modo misto ou simulado completo), com histórico de resultados.
⏱️ Pomodoro — cronômetro de foco integrado à rotina de estudos.
📈 Estatísticas — gráficos de desempenho e evolução (via Chart.js).
👤 Perfil — dados do usuário, XP acumulado e nível atual.
🤖 Agente de IA (Groq) — chat flutuante que usa a API da Groq para responder dúvidas, sugerir cronogramas e gerar quizzes; se a chave não estiver configurada ou a API estiver fora do ar, o app cai automaticamente em respostas locais (modo offline).


🛠️ Tecnologias Utilizadas


HTML5 — estrutura da aplicação (single-page, seções alternadas via JS)
Tailwind CSS (via CDN) — estilização utilitária
JavaScript (Vanilla) — toda a lógica de estado, navegação e integrações
Chart.js — gráficos de estatísticas de estudo
Font Awesome — ícones
Groq API (openai/v1/chat/completions) — agente de IA opcional, com seleção automática de modelo disponível e fallback caso o modelo configurado seja descontinuado
localStorage — persistência de dados no navegador (sem backend/servidor)


💻 Como Executar o Projeto

Por ser um arquivo HTML autocontido, não precisa de instalação nem servidor:


Clone o repositório:


bash   git clone https://github.com/Guilhermewew/estudaads.git


Entre no diretório:


bash   cd estudaads


Abra o arquivo ads.html diretamente no navegador (duplo clique ou Ctrl+O), ou sirva localmente:


bash   python -m http.server 8000

e acesse http://localhost:8000/ads.html.

🤖 Configurando o Agente de IA (opcional)

O app funciona 100% offline sem nenhuma configuração extra. Para habilitar as respostas via IA:


Crie uma conta gratuita em console.groq.com e gere uma API Key.
Dentro do app, clique no botão flutuante do Agente IA e escolha a opção de configurar a chave.
Cole a chave quando solicitado — ela é salva localmente no localStorage do navegador (groq_api_key), nunca é enviada a nenhum servidor além da própria API da Groq.



⚠️ Como a chave fica em localStorage, evite usar essa configuração em computadores compartilhados ou públicos.



💾 Persistência de Dados

Todos os dados (disciplinas, tarefas, flashcards, anotações, histórico de quiz, cronograma semanal e streak) são salvos localmente no navegador via localStorage. Isso significa que:


Os dados não são sincronizados entre dispositivos ou navegadores.
Limpar o cache/dados do site apaga todo o progresso.
Não há necessidade de backend, banco de dados ou conexão com a internet para o uso básico.


👤 Autor

Desenvolvido por Guilhermewew.

---

## 🛠️ Tecnologias Utilizadas

---

## 💻 Como Executar o Projeto

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/](https://github.com/)Guilhemewew/STUDY.git
   ```

2. **Entre no diretório:**
   ```bash
   cd STUDY
   ```

---

## 👤 Autor
Desenvolvido por [Guilhemewew](https://github.com/Guilhemewew).