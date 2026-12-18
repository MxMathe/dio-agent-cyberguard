# 🤖 DIO Agent

> Seu mentor com Inteligência Artificial para aprender mais e melhor na [DIO](https://dio.me) agora com especialização em Segurança da Informação (AppSec).

O **DIO Agent** é um agente de IA que acompanha você na sua jornada de estudos. Ele conhece as experiências da DIO (Bootcamps, Formações, Cursos, Desafios e muito mais) e ajuda você a estudar, praticar e planejar a sua carreira.

Você não precisa saber programar nem instalar nada complicado. Em **3 passos**, o seu mentor está pronto para usar.

---

## 🔐 Especialização em Segurança da Informação (AppSec)

O **DIO Agent** foi especializado em **Fundamentos de Segurança da Informação** e **AppSec** (segurança de aplicações), passando a atuar com a skill **Análise de vulnerabilidades (GuardAI)** se transformando no DIO Agent CyberGuard.

- **Por que essa especialização:** analisar segurança vai além de apenas "achar o bug" — exige método, vocabulário de mercado (**MITRE ATT&CK** e **CWE**), avaliação estruturada de risco e postura ética. O objetivo é trazer a capacidade de pensar como analistas de segurança (visão defensiva e ofensiva) para encontrar e corrigir falhas em código, configurações e laboratórios, sem entregar *exploits* prontos, ajudando a criar novos profissionais.

### 📂 Arquivos criados e alterados

- **Criado — [`agent/knowledge/security-basics.md`](agent/knowledge/security-basics.md):** base de conhecimento com os fundamentos de Segurança da Informação (Vulnerabilidade, Ameaça, Risco, Confidencialidade, Integridade, Disponibilidade e boas práticas).
- **Criado — [`skills/vulnerability-analysis/SKILL.MD`](skills/vulnerability-analysis/SKILL.MD):** definição da skill **GuardAI** com regras de segurança para ambiente controlado, processo em 7 etapas e formato padrão do relatório.
- **Criado — [`skills/vulnerability-analysis/README.MD`](skills/vulnerability-analysis/README.MD):** documentação explicando o funcionamento da skill, seu objetivo e a melhoria escolhida.
- **Alterado — [`agent/persona.md`](agent/persona.md):** adição da especialização em segurança para o agente assumir postura de profissional de AppSec, fazer perguntas de contexto antes de agir, avaliar riscos de forma estruturada e orientar boas práticas defensivas e ofensivas.
- **Alterado — [`AGENTS.md`](AGENTS.md):** registro da skill `Análise de vulnerabilidades` na tabela de roteamento de skills do agente.

---

## ✨ Três palavras para começar

- 🧠 **Agente de IA:** um chatbot responde perguntas. Um *agente* vai além: lê, planeja e executa passos para ajudar você a alcançar um objetivo. É a diferença entre alguém que explica o caminho e alguém que caminha junto com você.
- 🖥️ **Harness:** é o programa onde o agente roda. O agente é o mentor, e o harness é a sala onde vocês se encontram. O mesmo mentor atende em salas diferentes, por isso o DIO Agent funciona em vários harnesses.
- 🧩 **Skill:** é uma habilidade do agente, descrita em um guia passo a passo. Você não precisa chamar a skill: o agente percebe o que você precisa e usa a certa sozinho.

Esses e outros termos estão no [Glossário](docs/glossary.md).

---

## 🚀 Rodando o DIO Agent CyberGuard

### 1️⃣ Instale um harness

Qualquer harness da lista funciona: escolha um e siga a instalação da documentação oficial dele.

| Harness | Documentação oficial |
|---------|----------------------|
| Google Antigravity (recomendado) | https://antigravity.google/docs |
| Claude Code | https://code.claude.com/docs |
| Codex | https://developers.openai.com/codex |
| OpenCode | https://opencode.ai/docs |
| Hermes | https://hermes-agent.nousresearch.com/docs |

### 2️⃣ Baixe o DIO Agent CyberGuard e abra no harness

Baixe este repositório do jeito mais simples para você:

- **Com Git:** no terminal, rode `git clone https://github.com/MxMathe/dio-agent-cyberguard`
- **Sem Git:** no topo desta página, clique no botão verde **Code**, depois em **Download ZIP**, e extraia a pasta.

Depois, abra no harness a pasta do projeto, a que tem o arquivo `AGENTS.md` (pelo Git, ela se chama `dio-agent`; pelo .zip, `dio-agent-main`). O harness lê o `AGENTS.md` automaticamente e carrega o agente com as novas instruções de segurança. basta conversar naturalmente ou enviar um código, configuração ou cenário de laboratório pedindo uma análise de segurança.

### 3️⃣ Converse

Basta conversar naturalmente ou enviar um código, configuração ou cenário de laboratório pedindo uma análise de segurança ou qualquer duvida dentro das skills disponíveis. Nas primeiras vezes, vale usar um dos [modelos de prompt](#-modelos-de-prompt) abaixo: quanto mais contexto você dá, melhor o agente ajuda.

---

## 🧩 As skills do agente

| Skill | Para que serve | Experimente pedir |
|-------|----------------|-------------------|
| [Análise de vulnerabilidades (GuardAI)](skills/vulnerability-analysis/SKILL.MD) | Analisa falhas em código, configurações ou laboratório com postura AppSec, relatório de risco e correção segura | "Analise esse código de login para ver se há vulnerabilidades." |
| [Plano de estudos](skills/study-plan/SKILL.md) | Organiza o que estudar, em que ordem e em quanto tempo | "Quero concluir este Bootcamp em 2 meses, me ajuda?" |
| [Destravar desafio](skills/unblock-challenge/SKILL.md) | Conduz você até a solução de um desafio, sem dar a resposta pronta | "Travei nesse desafio, me ajuda?" |
| [Explicar conceito](skills/explain-concept/SKILL.md) | Explica conceitos de forma simples, com analogias e exemplos | "Não entendi o que é uma API." |
| [Pesquisa na web](skills/web-search/SKILL.md) | Responde dúvidas atuais (versões, lançamentos, mercado) com fontes citadas | "Qual a versão estável do Node hoje?" |
| [Revisão de portfólio](skills/portfolio-review/SKILL.md) | Dá feedback sobre o seu portfólio e GitHub antes de buscar vagas | "O que falta no meu GitHub para uma vaga júnior?" |
| [Caminho AI Builder](skills/ai-builder-path/SKILL.md) | Ajuda você a escolher o próximo passo na Carreira AI Builder | "Qual Formação AI Builder combina comigo?" |

A pesquisa na web usa a busca do seu harness. Se ele não tiver busca própria, veja [como conectar o You.com](docs/youcom-mcp.md), que tem uma opção gratuita.

---

## 📝 Modelos de prompt

Copie, preencha o que está entre colchetes e envie. Não precisa de formato perfeito: o agente pede mais detalhes se precisar.

**🔍 Análise de vulnerabilidades (GuardAI)**

```
Quero analisar uma possível vulnerabilidade em um projeto meu.
- O que é o sistema: [ex: API de login em Python, formulário web, servidor de laboratório]
- Onde roda: [laboratório, dev, produção]
- Dados tratados e o que quero proteger: [ex: credenciais de usuários, dados pessoais, banco de dados]
- Código, configuração ou cenário: [cole o trecho ou descreva o ambiente]
Me ajude a identificar o risco, classificar a severidade e corrigir a falha de forma segura.
```

---

## 🗂️ Estrutura do repositório

```
dio-agent/
├── README.md                        Este guia
├── AGENTS.md                        Definição do agente (lida pelo harness)
├── CLAUDE.md                        Atalho para o Claude Code
├── agent/
│   ├── persona.md                   A personalidade, tom e especialização em segurança do agente
│   └── knowledge/                   O que o agente sabe sobre a DIO e Segurança da Informação
│       └── security-basics.md       Fundamentos de Segurança da Informação (conceitos, pilares e boas práticas)
├── skills/                          Uma pasta por skill, cada uma com o seu SKILL.md
│   └── vulnerability-analysis/      Skill GuardAI de análise de vulnerabilidades (SKILL.MD e README.MD)
└── docs/
    ├── glossary.md          Glossário de termos
    └── youcom-mcp.md        Como conectar a busca do You.com
```

## 💬 Testes
*Entrada*
```text
Atue como um Especialista em AppSec. Leia o arquivo teste.py nesta pasta. Identifique se existe al
guma vulnerabilidade crítica, explique como um atacante poderia explorá-la, cite a técnica correspon
dente no MITRE ATT&CK e reescreva o código corrigindo a falha de uma forma segura
```
*Saida*
```text
Vulnerabilidade: possível armazenamento de senhas em texto puro (CWE-256; relacionado à CWE-522)  
Local: agent/teste.py, função fazer_login original.  
MITRE ATT&CK: T1552.001 — Credentials In Files, como correspondência aproximada se o banco ou seus backups puderem ser acessados. A ATT&CK descreve ações do atacante, não classifica diretamente a falha.  
Impacto: Alto — se a coluna password guardar senhas em claro e alguém obtiver acesso ao banco, poderá lê-las e tentar reutilizá-las em outras contas.  
Probabilidade: Média — depende de acesso ao arquivo do banco ou a um backup; o trecho não mostra como esses recursos são protegidos.  
Severidade: Alta, condicional — não há evidência suficiente para chamar a falha de crítica.  
SQL injection: não identificada; a consulta original usa parâmetros ?, que separam os dados do comando SQL.

Reescrevi o arquivo. A nova versão usa salt aleatório e hashlib.scrypt para armazenar hashes, consulta parametrizada e comparação em tempo constante com hmac.compare_digest.

Validei a criação do usuário, login correto, senha incorreta, entrada com formato semelhante a SQL e armazenamento sem senha em claro; os quatro testes retornaram os resultados esperados.      

Importante: a nova versão espera as colunas password_salt e password_hash. Um banco existente com a coluna antiga password precisa de migração controlada antes de usar o código; CREATE TABLE IF NOT EXISTS não converte a tabela existente.
```
*Entrada*
```text
Atue novamente como um Especialista em AppSec. Leia o arquivo teste.py nesta pasta. Identifique se ainda existe alguma vulnerabilidade crítica.
```
*Saida*
```text
Não identifiquei vulnerabilidade crítica no arquivo agent/teste.py atual. Ele usa consultas parametrizadas, salt aleatório por usuário e scrypt para armazenar senhas; a comparação do hash também é feita com hmac.compare_digest.

Há dois riscos residuais, dependentes de como a função é usada:

- Não há limitação de tentativas no arquivo. Se fazer_login estiver exposto a chamadas remotas, tentativas repetidas podem viabilizar força bruta. Referências: CWE-307 e MITRE ATT&CK T1110 — Brute Force.
- Para um usuário inexistente, a função retorna antes de calcular scrypt; essa diferença de tempo pode ajudar a descobrir quais nomes de usuário existem. Referência: CWE-208.

Esses pontos não tornam o trecho, por si só, crítico. O arquivo também não permite avaliar a exposição do banco, backups, controles do sistema que chama a função ou migração dos dados antigos.
```

---

## 💬 Consideração final

O **DIO Agent CyberGuard** nasce da evolução do DIO Agent original ao unir mentoria em tecnologia com **Fundamentos de Segurança da Informação** e **AppSec**. Com a skill **Análise de vulnerabilidades (GuardAI)**, o agente deixa de apenas responder dúvidas técnicas e passa a conduzir o estudante com método de mercado (**MITRE ATT&CK**, **CWE** e avaliação padronizada de **Impacto**, **Probabilidade** e **Severidade**), sempre priorizando o uso ético em laboratório e a construção de correções seguras.

A proposta central continua a mesma: aprender na prática, desenvolver pensamento crítico — tanto defensivo quanto ofensivo — e formar profissionais mais autônomos e preparados para os desafios reais de desenvolvimento e segurança.

Mesmo com resultados positivos nos testes, as analises do DIO Agent CyberGuard não garantem total confiança e ausência de qualquer tipo de vulnerabilidade, o agente foi feito para estudo e apoiar o desenvolvedor. Sempre é importante frisar a importância de seguir boas praticas e  a utilização ética.
