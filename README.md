<div align="center">

# 💰 FinanChat

### Agente financeiro pessoal criado com Vibe Coding e Lovable

Protótipo conceitual de uma aplicação de finanças pessoais que permite registrar gastos, acompanhar metas e receber insights financeiros por meio de uma interface conversacional.

![Lovable](https://img.shields.io/badge/Lovable-Prototipação-FF5A5F?style=for-the-badge)
![Microsoft Copilot](https://img.shields.io/badge/Microsoft_Copilot-Planejamento-7F52FF?style=for-the-badge\&logo=microsoft\&logoColor=white)
![Vibe Coding](https://img.shields.io/badge/Vibe_Coding-IA_Generativa-8A2BE2?style=for-the-badge)
![DIO](https://img.shields.io/badge/DIO-Desafio_de_Projeto-E94D5F?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Protótipo_conceitual-yellow?style=for-the-badge)

</div>

---

## 📌 Sobre o projeto

O **FinanChat** é um conceito de aplicativo de organização financeira pessoal baseado em uma experiência conversacional.

A proposta é reduzir a complexidade encontrada em aplicativos tradicionais de finanças, substituindo parte dos formulários e lançamentos manuais por mensagens em linguagem natural.

Em vez de preencher vários campos, o usuário poderia registrar uma despesa escrevendo:

```text
Gastei R$ 50 no supermercado.
```

A aplicação interpretaria a mensagem, identificaria o valor, classificaria a transação e atualizaria os indicadores financeiros.

O projeto foi desenvolvido durante um desafio da **Digital Innovation One — DIO**, utilizando técnicas de Vibe Coding e ferramentas de inteligência artificial para transformar uma ideia em um protótipo visual.

> Este repositório documenta o conceito, o PRD e o processo de criação. O código-fonte completo do aplicativo não está disponível neste repositório.

---

## 💡 Proposta de valor

A principal proposta do FinanChat é:

> Controlar as finanças por meio de uma conversa simples, semelhante a enviar mensagens para um assistente financeiro.

O produto busca atender pessoas que:

* estão começando a organizar as finanças;
* consideram planilhas complexas;
* esquecem de registrar despesas;
* desejam visualizar seus gastos com simplicidade;
* precisam de ajuda para criar metas;
* preferem uma interface conversacional.

---

## 🎯 Objetivos

Os principais objetivos do projeto são:

* simplificar o registro de gastos;
* reduzir a quantidade de formulários;
* permitir entradas em linguagem natural;
* classificar transações automaticamente;
* ajudar o usuário a acompanhar metas;
* apresentar relatórios simples;
* gerar insights financeiros;
* explorar IA como ferramenta de desenvolvimento;
* praticar criação e refinamento de PRD;
* documentar um fluxo de Vibe Coding.

---

## 🧩 Problema identificado

Muitas pessoas abandonam o controle financeiro porque as soluções tradicionais exigem:

* preenchimento manual;
* muitas categorias;
* planilhas complexas;
* conhecimento financeiro prévio;
* atualização constante;
* navegação por várias telas.

O FinanChat propõe reduzir essa fricção por meio de uma interface em formato de chat.

---

## 👥 Público-alvo

O projeto foi pensado principalmente para:

* iniciantes em organização financeira;
* estudantes;
* jovens profissionais;
* pessoas que nunca utilizaram planilhas financeiras;
* usuários que preferem aplicações simples;
* pessoas que desejam acompanhar gastos cotidianos.

---

## ✨ Funcionalidades planejadas

### 💬 Registro de gastos por conversa

O usuário informa uma despesa em linguagem natural:

```text
Paguei R$ 120 de energia.
```

A aplicação deverá identificar:

```text
Valor: R$ 120,00
Categoria: Contas
Descrição: Energia
Tipo: Despesa
```

---

### 🧠 Classificação automática

O agente deverá interpretar a descrição e sugerir uma categoria.

Exemplos:

| Mensagem                     | Categoria sugerida |
| ---------------------------- | ------------------ |
| Gastei R$ 40 no mercado      | Alimentação        |
| Paguei R$ 90 de internet     | Contas             |
| Coloquei R$ 100 de gasolina  | Transporte         |
| Comprei um remédio por R$ 35 | Saúde              |
| Recebi R$ 2.500 de salário   | Receita            |

A classificação automática deverá permitir correção manual quando necessário.

---

### 📊 Dashboard financeiro

O painel deverá apresentar informações como:

* total de receitas;
* total de despesas;
* saldo atual;
* despesas por categoria;
* evolução mensal;
* gastos recentes;
* progresso das metas.

---

### 🎯 Metas financeiras

O usuário poderá criar objetivos como:

* reserva de emergência;
* viagem;
* compra de equipamento;
* pagamento de dívidas;
* curso;
* investimento.

Exemplo:

```text
Meta: Reserva de emergência
Objetivo: R$ 6.000
Valor acumulado: R$ 2.400
Progresso: 40%
```

---

### 💡 Insights financeiros

O agente poderá gerar mensagens educativas baseadas no histórico.

Exemplos:

```text
Você gastou 20% menos com delivery neste mês.
```

```text
Os gastos com transporte aumentaram em relação ao mês anterior.
```

```text
Mantendo esse ritmo, sua meta poderá ser concluída em quatro meses.
```

Esses insights devem ser tratados como apoio à organização pessoal, não como consultoria financeira profissional.

---

### 🎤 Entrada por voz

Uma possível evolução é permitir o registro de transações por áudio.

Exemplo:

```text
Gastei vinte e cinco reais no almoço.
```

A aplicação converteria o áudio em texto antes de processar a transação.

> A entrada por voz pertence ao escopo planejado. Sua implementação não está comprovada neste repositório.

---

## 🔄 Fluxo de uso

```mermaid
flowchart TD
    A[Usuário envia uma mensagem] --> B[Interpretar linguagem natural]
    B --> C[Identificar valor e descrição]
    C --> D[Sugerir categoria]
    D --> E[Solicitar confirmação]
    E --> F[Registrar transação]
    F --> G[Atualizar dashboard]
    G --> H[Gerar insight financeiro]
```

---

## 🧠 Exemplo de interação

```text
Usuário:
Gastei 80 reais no supermercado.

FinanChat:
Identifiquei uma despesa de R$ 80,00 na categoria Alimentação.
Deseja confirmar?

Usuário:
Sim.

FinanChat:
Despesa registrada com sucesso.
Você já utilizou 62% do seu orçamento de alimentação neste mês.
```

---

## 📝 Product Requirements Document

O PRD utilizado para orientar a geração do protótipo foi estruturado com:

* contexto;
* problema;
* público-alvo;
* funcionalidades principais;
* comportamento esperado;
* formato do entregável.

### Contexto

Criar uma aplicação de finanças pessoais que funcione principalmente por meio de conversas.

### Problema

Aplicativos financeiros podem exigir muito preenchimento manual e pouca personalização, afastando usuários iniciantes.

### Público-alvo

Pessoas que desejam organizar as finanças de maneira simples e acessível.

### Funcionalidades principais

1. Registrar gastos em linguagem natural.
2. Classificar transações.
3. Criar e acompanhar metas.
4. Gerar dicas de economia.
5. Exibir relatórios simplificados.

### Entregável inicial

Gerar um plano de MVP com:

* principais telas;
* recursos necessários;
* fluxo do usuário;
* proposta de validação.

---

## 🧱 Arquitetura conceitual

```mermaid
flowchart LR
    A[Interface de chat] --> B[Interpretador de mensagens]
    B --> C[Gerenciador de transações]
    C --> D[Banco de dados]
    D --> E[Dashboard]
    D --> F[Metas]
    D --> G[Gerador de insights]
    G --> A
```

Essa arquitetura representa uma proposta de evolução. Ela não corresponde necessariamente à implementação atual do protótipo criado no Lovable.

---

## 🛠️ Ferramentas utilizadas

| Ferramenta        | Aplicação                                       |
| ----------------- | ----------------------------------------------- |
| Microsoft Copilot | Brainstorming e refinamento do PRD              |
| Lovable           | Geração do protótipo visual                     |
| Vibe Coding       | Desenvolvimento orientado por linguagem natural |
| GitHub            | Documentação do processo                        |
| Markdown          | Estruturação do README                          |
| DIO               | Contexto educacional do desafio                 |

---

## 🤖 O que é Vibe Coding?

Vibe Coding é uma abordagem de criação de software em que o desenvolvedor descreve objetivos, interfaces e comportamentos em linguagem natural, enquanto ferramentas de IA auxiliam na geração e modificação da solução.

Um fluxo típico pode ser:

```mermaid
flowchart LR
    A[Definir problema] --> B[Escrever prompt ou PRD]
    B --> C[IA gera protótipo]
    C --> D[Revisar resultado]
    D --> E[Refinar instruções]
    E --> C
    D --> F[Validar solução]
```

Essa abordagem não elimina a necessidade de conhecimento técnico.

O desenvolvedor continua responsável por:

* validar requisitos;
* revisar o código;
* identificar falhas;
* avaliar segurança;
* proteger dados;
* testar regras;
* controlar o escopo;
* verificar custos;
* decidir o que será publicado.

---

## 🖼️ Protótipo

O protótipo visual foi criado com Lovable a partir do PRD documentado neste repositório.

### Demonstração

[Visualizar projeto no Lovable](https://lovable.dev/projects/bead4318-8e49-4237-b730-efac2531b396)

> O acesso ao projeto pode depender das configurações de publicação e disponibilidade da plataforma Lovable.

---

## 📁 Estrutura atual do repositório

```text
Agente-financeiro-pessoal-vibe-code-lovable-dio/
│
└── README.md
```

Atualmente, o repositório contém somente a documentação do projeto.

Não estão disponíveis aqui:

* código-fonte;
* componentes da interface;
* configuração de banco de dados;
* migrations;
* funções de backend;
* integração com modelo de IA;
* testes;
* configuração de implantação.

---

## 📁 Estrutura recomendada

Caso o projeto seja exportado e evoluído, uma estrutura possível seria:

```text
financhat/
│
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── hooks/
│   └── utils/
│
├── public/
├── docs/
│   ├── prd.md
│   ├── casos-de-uso.md
│   └── arquitetura.md
│
├── tests/
├── .env.example
├── package.json
└── README.md
```

---

## 🔐 Segurança e privacidade

Uma aplicação financeira precisa tratar dados sensíveis com cuidado.

Uma versão real deverá considerar:

* autenticação;
* autorização;
* isolamento dos dados por usuário;
* conexão segura;
* criptografia;
* proteção de tokens;
* variáveis de ambiente;
* políticas de acesso;
* auditoria;
* exclusão de conta;
* exportação de dados;
* conformidade com a LGPD.

Nunca devem ser enviados para prompts ou repositórios públicos:

* senhas;
* números completos de cartões;
* tokens;
* chaves de API;
* documentos pessoais;
* informações bancárias confidenciais.

---

## ⚠️ Limites do agente financeiro

O agente deve evitar:

* prometer resultados financeiros;
* recomendar investimentos sem contexto;
* assumir o papel de consultor financeiro;
* inventar informações;
* realizar transações sem confirmação;
* alterar dados silenciosamente;
* classificar gastos como certeza absoluta.

Mensagens educativas devem ser apresentadas como apoio à organização financeira.

Exemplo:

```text
Com base nas informações registradas, seus gastos com alimentação aumentaram.
```

Evite:

```text
Você deve investir todo o seu dinheiro neste produto.
```

---

## 🧪 Plano de validação

Antes de construir uma versão completa, o conceito pode ser validado com um protótipo.

### Hipótese

Usuários iniciantes consideram mais simples registrar gastos por conversa do que por formulários tradicionais.

### Teste inicial

Apresentar o protótipo a um pequeno grupo de usuários e solicitar tarefas como:

1. registrar uma despesa;
2. corrigir uma categoria;
3. criar uma meta;
4. visualizar o saldo;
5. encontrar o maior gasto do mês.

### Métricas

| Métrica                | Objetivo                             |
| ---------------------- | ------------------------------------ |
| Taxa de conclusão      | Verificar se o fluxo é compreensível |
| Tempo por tarefa       | Comparar chat e formulário           |
| Erros de classificação | Avaliar interpretação das mensagens  |
| Satisfação             | Medir facilidade percebida           |
| Intenção de uso        | Avaliar interesse pelo produto       |

---

## ⚠️ Limitações atuais

O projeto possui limitações importantes:

* o repositório não contém código-fonte;
* não há banco de dados disponível;
* não existe integração de IA documentada;
* o funcionamento real do chat não está comprovado;
* não há autenticação;
* não existem testes;
* não há documentação técnica da implementação;
* não existe evidência de implantação independente;
* algumas funcionalidades estão apenas no escopo conceitual;
* a captura de tela aparece duplicada no README anterior.

---

## 🗺️ Próximas melhorias

O projeto poderá evoluir com:

* exportação do código do Lovable;
* inclusão do código no GitHub;
* autenticação de usuários;
* banco de dados;
* cadastro de receitas e despesas;
* edição e exclusão de transações;
* categorias personalizadas;
* criação de metas;
* dashboard funcional;
* integração com modelo de linguagem;
* confirmação antes de registrar dados;
* testes automatizados;
* responsividade;
* documentação da arquitetura;
* política de privacidade;
* implantação pública;
* criação de uma demonstração em vídeo.

---

## 📚 Aprendizados desenvolvidos

Durante o projeto foram praticados:

* definição de problema;
* identificação do público-alvo;
* criação de proposta de valor;
* elaboração de PRD;
* engenharia de prompts;
* refinamento iterativo;
* prototipação assistida por IA;
* Vibe Coding;
* definição de MVP;
* análise crítica de respostas geradas;
* documentação de produto.

---

## 🧠 Reflexão sobre o processo

A qualidade da solução gerada pela IA depende diretamente da clareza das instruções.

A criação de um PRD antes da prototipação ajudou a definir:

* problema;
* público;
* funcionalidades;
* comportamento;
* linguagem;
* limites do produto.

O aprendizado central do projeto é que trabalhar com IA não significa aceitar automaticamente o primeiro resultado.

O processo exige:

* orientar;
* revisar;
* questionar;
* corrigir;
* testar;
* decidir.

---

## 🎓 Contexto educacional

Projeto desenvolvido durante um desafio da **Digital Innovation One — DIO**, com foco na criação de soluções digitais utilizando inteligência artificial, Vibe Coding e a plataforma Lovable.

O repositório funciona como registro do processo de ideação e prototipação do FinanChat.

---

## 👨‍💻 Autor

Desenvolvido por **Ernesto — ONestoDev**.

[![GitHub](https://img.shields.io/badge/GitHub-ONestoDev-181717?style=for-the-badge\&logo=github)](https://github.com/ONestoDev)

---

## 📄 Créditos e licença

Este projeto possui finalidade educacional.

Lovable, Microsoft Copilot e DIO são marcas pertencentes aos seus respectivos proprietários.

A disponibilização do protótipo e dos materiais deve respeitar os termos de uso das plataformas utilizadas.
