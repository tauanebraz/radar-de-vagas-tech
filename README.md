# 🔎 Radar de Vagas Tech
Automação para coleta, filtragem e organização de oportunidades na área de tecnologia, desenvolvida com n8n e integração de diferentes fontes de dados.

### Sobre o projeto
O **Radar de Vagas Tech** é um projeto pessoal criado para tornar a busca por oportunidades profissionais mais organizada e eficiente.

A automação reúne vagas de diferentes fontes, aplica critérios de filtragem e compara os registros encontrados com oportunidades já armazenadas, reduzindo a ocorrência de duplicidades.

Além disso, envia por e-mail as novas oportunidades encontradas no dia.
## Problema que busca resolver
A procura por vagas de tecnologia envolve consultar diferentes plataformas, analisar descrições e identificar oportunidades compatíveis com os objetivos profissionais.

Esse processo pode ser repetitivo e consumir bastante tempo.

O Radar busca reduzir esse trabalho manual por meio da integração de fontes de dados e da automatização da coleta, filtragem e organização das oportunidades.

## ⚙️ Como funciona

O projeto possui dois fluxos de coleta:

**Coleta pelo Adzuna:**

- Acionamento automático por agendamento
- Consulta à API do Adzuna
- Divisão e processamento dos resultados
- Aplicação de filtros para selecionar oportunidades
- Remoção de registros duplicados
- Armazenamento das vagas no Google Sheets
- Envio das novas oportunidades do dia por e-mail

**Coleta pelo LinkedIn:**
- Solicitação de dados por meio de uma integração de coleta do LinkedIn
- Extração de conteúdo HTML
- Tratamento das informações utilizando JavaScript
- Aplicação de filtros
- Consulta à planilha com vagas já registradas
- Comparação dos conjuntos de dados para identificar novas oportunidades
- Armazenamento dos registros no Google Sheets

**Notificações**<br>
Integração com Gmail para envio automático das novas vagas encontradas pelo fluxo do Adzuna, diretamente para o e-mail.

## 🖥️ Demonstração do workflow
O projeto é executado localmente no n8n, utilizando Docker como ambiente de execução.

## 🛠️ Tecnologias e ferramentas
- **n8n:** construção e execução dos fluxos de automação.
- **Docker:** execução do ambiente local.
- **JavaScript:** tratamento e extração de informações.
- **APIs e requisições HTTP:** integração com fontes de dados.
- **HTML:** extração de conteúdo.
- **JSON:** estruturação e manipulação dos dados.
- **Google Sheets:** armazenamento e comparação de registros.
- **Gmail:** integração para envio de mensagens.

## 🚧 Status do projeto
Em desenvolvimento. O projeto recebe melhorias nas integrações, nos critérios de filtragem e no processamento das oportunidades.
