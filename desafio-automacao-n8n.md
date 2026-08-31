# Desafio: Automação Inteligente com N8N

Este repositório contém a solução do desafio de projeto da DIO para a criação de um prompt de automação utilizando o N8N.

## 🧱 Passo 1: Definição da Automação

Quero criar uma automação no N8N para **monitorar e filtrar vagas de emprego de tecnologia via RSS e notificar as oportunidades relevantes**.

**Público ou responsável:**
Estudantes e desenvolvedores em busca de novas oportunidades de trabalho.

**Resultado esperado:**
Receber uma mensagem automática no Discord (ou Telegram) apenas com as vagas que contêm as palavras-chave de interesse (ex: "Junior", "Python", "Inteligência Artificial"), economizando tempo de busca manual diária.

---

## 🧱 Passo 2: Contexto e Regras

**Ferramentas envolvidas:**
Feed RSS (fonte de vagas), N8N (orquestração e lógica) e Discord/Telegram (notificação).

**Fluxo desejado:**
1. Ler o feed RSS de um portal de vagas periodicamente (ex: todos os dias às 09:00 e 17:00).
2. Filtrar os itens recebidos verificando se o título ou a descrição contêm palavras-chave específicas.
3. Formatar os dados das vagas que passarem no filtro.
4. Enviar uma mensagem para um canal do Discord com o título da vaga, empresa e o link para aplicação.

**Regras importantes:**
* Ignorar vagas que não contenham as palavras-chave especificadas.
* Processar apenas os itens novos/recentes para evitar o envio de notificações duplicadas.

---

## 🧱 Passo 3: Prompt Final para o Especialista N8N

**Prompt:**

> Atue como um especialista em N8N.
>
> Crie uma automação para monitorar e filtrar vagas de emprego de tecnologia via RSS e notificar as oportunidades relevantes.
>
> Público:
> Estudantes e desenvolvedores em busca de vagas.
>
> Ferramentas envolvidas:
> RSS Feed, N8N e Discord.
>
> Fluxo:
> Ler o feed RSS periodicamente, filtrar por palavras-chave específicas no título/descrição, formatar a mensagem e enviar para o Discord.
>
> Regras:
> Ignorar vagas sem as palavras-chave. Certificar-se de processar apenas vagas recentes para evitar duplicidade de mensagens.
>
> Explique quais nós do N8N devem ser utilizados e a lógica de funcionamento do workflow.

---

## 🤖 Resposta do Especialista (Simulação da Estrutura no N8N)

Para construir esse workflow no N8N gratuitamente e rodando de forma local, você utilizará a seguinte sequência de nós (Nodes):

1. **Schedule Trigger (Node):**
   * **Função:** Iniciar o workflow de forma automática e recorrente.
   * **Configuração:** Pode ser configurado para rodar a cada X horas ou em horários fixos (ex: Cron job para rodar todos os dias úteis às 09h).

2. **RSS Read (Node):**
   * **Função:** Buscar os dados das vagas em formato XML/RSS.
   * **Configuração:** Você insere a URL do feed RSS do site de vagas escolhido (ex: Remotive, WeWorkRemotely, StackOverflow Jobs). O nó retornará uma lista (array) de itens correspondentes às vagas.

3. **IF (Node):**
   * **Função:** Atuar como o filtro para as palavras-chave.
   * **Configuração:** Configurar condições para verificar se a string do campo `title` ou `description` contém as palavras desejadas (ex: "Junior", "Python", "Data"). Você pode usar a operação "Contains" ou até mesmo "Regex" para buscas mais avançadas. Apenas os itens que retornarem *True* continuarão no fluxo.

4. **Code ou Set (Node) - Opcional:**
   * **Função:** Preparar o texto da mensagem.
   * **Configuração:** Usado para criar uma string formatada mais amigável, mesclando o título da vaga, data de publicação e o link do feed, gerando um campo como `mensagem_pronta`.

5. **Discord (Node):**
   * **Função:** Enviar a notificação final.
   * **Configuração:** Autenticado via Webhook URL do seu servidor/canal do Discord. Mapeia a `mensagem_pronta` para ser enviada diretamente no chat.

**Lógica Geral de Funcionamento:**
O Schedule "acorda" o workflow no horário estipulado. O nó RSS faz a requisição e puxa dezenas de vagas publicadas. O N8N automaticamente itera sobre cada vaga recebida; o nó IF descarta o que não é da sua área de interesse e passa adiante apenas as vagas relevantes. O nó Discord recebe os dados finais e posta cada vaga filtrada para você no seu canal privado, criando um assistente pessoal perfeito para buscar empregos!
