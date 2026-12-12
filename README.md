# CofreSmart — Cofre Estoque Inteligente

> Cada retirada do cofre vira previsão de demanda e compra na hora certa.

---

> **3º Lugar na Trilha Einsan Tech — Hackathon Connect 7.0**
> 14º lugar geral entre 76 participantes | Nota média: 8,5/10

Certificado oficial: [docs/certificado-hackathon-connect-7.0.pdf](docs/certificado-hackathon-connect-7.0.pdf)

![Pódio da Trilha Einsan Tech — 3º lugar](docs/podio-trilha-einsan-tech.png)

---

> **Aviso de dados de teste:** Todos os dados do protótipo são simulados, no formato que um cofre real enviaria; nada aqui são dados reais de farmácia.

## O Desafio

**Hackathon Connect 7.0 — Trilha Einsan Tech**

A Einsan Tech propõe hardware de segurança para farmácias: cofres refrigerados com retardo de abertura, desenvolvidos para reduzir o impacto de assaltos a produtos de alto valor como canetas emagrecedoras e medicamentos refrigerados de uso controlado.

O desafio apresentado pela banca foi:

- **Pergunta oficial:** Como transformar dados de estoque e consumo em inteligência para prever a demanda e orientar a reposição e a compra de medicamentos de alto custo refrigerados?
- **Contexto:** O cofre já existe e já registra cada abertura. O problema é que esses dados de movimentação ficam sem uso; não há previsão de demanda, não há controle de validade por lote e não há aviso de quando e quanto comprar.
- **Restrição central da banca:** A solução precisa ser economicamente viável para não encarecer um produto que já tem alto valor agregado.

Minha atuação foi de **Líder Técnico e Engenheiro de Software**: defini a arquitetura em 6 camadas, escrevi e testei todo o código de produção, integrei os modelos estatísticos de previsão e o assistente de IA, e coordenei a divisão de trabalho da equipe.

## A Solução

Sistema integrado que dá baixa automática no estoque a cada retirada do cofre, prevê o consumo de cada medicamento com modelos estatísticos de média móvel e suavização exponencial, calcula ponto de pedido e quantidade sugerida com nível de serviço de 95%, controla lotes por FEFO (First Expired, First Out), detecta anomalias de demanda via z-score e comunica o fornecedor e o gestor da farmácia quando e quanto comprar — tudo em um painel web com assistente de IA determinístico sobre os dados já processados pelo pipeline.

A escolha por modelos simples e explicáveis foi uma resposta direta ao ponto de atenção da banca: a solução funciona sem GPU, sem re-treinamento contínuo e sem infraestrutura cara, tornando a integração ao cofre existente financeiramente viável.

## Demonstração Online

O painel interativo está publicado e acessível no Streamlit Community Cloud:
- Link da aplicação: [cofre-estoque-inteligente-7uvxcnxc5dhfyr29ifx9vg.streamlit.app](https://cofre-estoque-inteligente-7uvxcnxc5dhfyr29ifx9vg.streamlit.app/)

## Apresentação

O arquivo da apresentação executiva do projeto está disponível no repositório:
- Apresentação em PDF: [docs/apresentacao.pdf](docs/apresentacao.pdf)

<details>
<summary>Ver os slides</summary>

<table>
<tr>
<td align="center"><img src="docs/slides/slide-01.png" width="320" alt="Slide 1: Cofre Estoque Inteligente"><br><sub>Slide 1: Cofre Estoque Inteligente</sub></td>
<td align="center"><img src="docs/slides/slide-02.png" width="320" alt="Slide 2: Medicamento caro, refrigerado e alvo de assalto"><br><sub>Slide 2: Medicamento caro, refrigerado e alvo de assalto</sub></td>
<td align="center"><img src="docs/slides/slide-03.png" width="320" alt="Slide 3: Do cofre à compra, sem planilha"><br><sub>Slide 3: Do cofre à compra, sem planilha</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/slides/slide-04.png" width="320" alt="Slide 4: Seis camadas, do cofre ao painel"><br><sub>Slide 4: Seis camadas, do cofre ao painel</sub></td>
<td align="center"><img src="docs/slides/slide-05.png" width="320" alt="Slide 5: Tudo o que você vai ver a seguir usa dados de teste"><br><sub>Slide 5: Tudo o que você vai ver a seguir usa dados de teste</sub></td>
<td align="center"><img src="docs/slides/slide-06.png" width="320" alt="Slide 6: Visão geral: estoque e cobertura"><br><sub>Slide 6: Visão geral: estoque e cobertura</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/slides/slide-07.png" width="320" alt="Slide 7: Compras sugeridas e lotes (FEFO)"><br><sub>Slide 7: Compras sugeridas e lotes (FEFO)</sub></td>
<td align="center"><img src="docs/slides/slide-08.png" width="320" alt="Slide 8: Previsão de consumo e anomalias"><br><sub>Slide 8: Previsão de consumo e anomalias</sub></td>
<td align="center"><img src="docs/slides/slide-09.png" width="320" alt="Slide 9: Quanto comprar e até quando"><br><sub>Slide 9: Quanto comprar e até quando</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/slides/slide-10.png" width="320" alt="Slide 10: Assistente de IA no painel"><br><sub>Slide 10: Assistente de IA no painel</sub></td>
<td align="center"><img src="docs/slides/slide-11.png" width="320" alt="Slide 11: Valor além da previsão"><br><sub>Slide 11: Valor além da previsão</sub></td>
<td align="center"><img src="docs/slides/slide-12.png" width="320" alt="Slide 12: Solução leve para um produto de alto valor"><br><sub>Slide 12: Solução leve para um produto de alto valor</sub></td>
</tr>
<tr>
<td align="center"><img src="docs/slides/slide-13.png" width="320" alt="Slide 13: Do protótipo à produção"><br><sub>Slide 13: Do protótipo à produção</sub></td>
<td></td>
<td></td>
</tr>
</table>

</details>

## Arquitetura

O fluxo completo da informação opera nas seguintes camadas:

```
Cofre Refrigerado -> Coleta de Dados -> Tratamento -> Previsão -> Reposição -> Alertas -> Painel
```

- **Cofre Refrigerado:** Gera registros a cada abertura contendo medicamento, lote, data de validade, quantidade e data/hora.
- **Coleta de Dados:** Recebe os eventos brutos e realiza a persistência estruturada em arquivos CSV e banco relacional SQLite local.
- **Tratamento:** Processa e consolida as movimentações em saldo de estoque atual e série temporal agregada de consumo diário.
- **Previsão:** Aplica modelos estatísticos de média móvel e suavização exponencial, selecionando o modelo com menor erro por medicamento.
- **Reposição:** Calcula estoque de segurança, ponto de pedido, quantidade sugerida e data limite de solicitação para nível de serviço de 95%.
- **Alertas:** Gera comunicados direcionados ao fornecedor e ao gestor da farmácia sobre compras necessárias, lotes críticos e anomalias.
- **Painel:** Disponibiliza interface interativa com indicadores operacionais, gráficos de consumo, previsões e assistente de IA.

Documentação técnica complementar: [docs/arquitetura.md](docs/arquitetura.md).

## Funcionalidades

Recursos implementados e validados no código da aplicação:
- **Previsão por média móvel e suavização exponencial:** Comparação de modelos estatísticos com seleção do menor MAPE via backtesting temporal.
- **Ponto de pedido e quantidade sugerida:** Cálculo automático de reposição baseado em consumo médio, prazo de entrega do fornecedor e estoque de segurança para 95% de nível de serviço.
- **Controle FEFO (First Expired, First Out):** Rastreamento de saldo individualizado por lote e avisos preventivos para itens com vencimento em até 30 dias.
- **Detecção de anomalias:** Identificação estatística de picos ou quedas incomuns de demanda baseada no método de z-score.
- **Alertas operacionais simulados:** Emissão de comunicados padronizados para fornecedores e gestores sobre compras imediatas e controle de validades.
- **Painel visual em Streamlit:** Visualização analítica com KPIs de estoque, gráficos comparativos de cobertura, curvas de projeção e filtros interativos.
- **Assistente de IA integrado:** Agente conversacional que atua sobre o contexto calculado, regido pelas regras de negócio e restrições descritas em [agent.md](agent.md).
- **Seleção e fallback de provedores de LLM:** Alternância manual e automática entre múltiplos provedores compatíveis (Anthropic, OpenAI, Groq, Google Gemini, OpenRouter e endpoints locais).
- **Controle de sessão e fatos pré-calculados:** Limite de 15 perguntas por sessão no painel e pré-cálculo em Python de rankings e maiores picos para garantir respostas exatas sem depender de ordenação pelo modelo.

## Como Rodar

### Pré-requisitos
- Python 3.10 ou superior
- Git

### Preparação do ambiente

No Linux (Ubuntu / Linux Mint) - Bash:
```bash
git clone https://github.com/Rafael-Boaro/cofre-estoque-inteligente.git
cd cofre-estoque-inteligente
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

No Windows - PowerShell:
```powershell
git clone https://github.com/Rafael-Boaro/cofre-estoque-inteligente.git
cd cofre-estoque-inteligente
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

### Comandos de execução

Com o ambiente virtual ativo, utilize os comandos do projeto:

1. Executar os testes automatizados:
```bash
pytest
```

2. Gerar dados simulados de eventos do cofre:
```bash
python scripts/gerar_dados.py
```

3. Executar o pipeline de tratamento, previsão e reposição:
```bash
python scripts/rodar_pipeline.py
```

4. Iniciar o painel no navegador:
```bash
streamlit run app/painel.py
```

### Assistente de IA

O assistente no painel funciona opcionalmente. Para utilizá-lo com chaves de provedores de IA:
- No ambiente local: copie [.streamlit/secrets.toml.example](.streamlit/secrets.toml.example) para `.streamlit/secrets.toml` e preencha apenas os provedores desejados. Nunca versione esse arquivo.
- No Streamlit Community Cloud: adicione as mesmas variáveis em **Settings > Secrets** da aplicação publicada.

| Variável | Obrigatória | Descrição |
|---|---|---|
| `LLM_PROVIDER` | Não | Provedor principal (`groq`, `gemini`, `openai`, `anthropic`, `openrouter` ou endpoint compatível) |
| `LLM_FALLBACKS` | Não | Ordem de fallback automático entre provedores (ex.: `gemini,openai,anthropic`) |
| `GROQ_API_KEY`, `GEMINI_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `OPENROUTER_API_KEY` | Conforme provedor | Chave de API do provedor escolhido (e variáveis opcionais `*_MODEL`) |
| `LLM_BASE_URL`, `LLM_API_KEY`, `LLM_MODEL` | Apenas local/genérico | Configuração de endpoint compatível com OpenAI (ex.: Ollama, vLLM) |

- Para validar a conexão e a latência dos provedores configurados:
```bash
python scripts/testar_provedores.py
```

## Estrutura do Projeto

```text
cofre-estoque-inteligente/
├── app/                  Painel web interativo em Streamlit
├── data/                 Arquivos brutos simulados e tabelas processadas pelo pipeline
├── docs/                 Documentação da arquitetura, certificado e apresentação (PDF e slides)
├── scripts/              Scripts de geração de dados, execução do pipeline e testes operacionais
├── src/                  Módulos de coleta, tratamento, previsão, reposição, alertas e assistente
├── tests/                Suíte de testes automatizados com pytest (incluindo validação de não-vazamento de chaves)
├── .streamlit/           Configuração de temas e exemplo de segredos para execução local e em nuvem
├── agent.md              Instruções de sistema e regras de negócio do assistente conversacional
├── LICENSE               Licença MIT
├── requirements.txt      Relação de dependências do ambiente Python
└── README.md             Documentação central do projeto
```

## Tecnologias

Bibliotecas e dependências verificadas em [requirements.txt](requirements.txt):
- **pandas:** Manipulação e estruturação de séries temporais e tabelas relacionais.
- **numpy:** Operações numéricas e cálculos matemáticos.
- **plotly:** Renderização de gráficos analíticos e interativos.
- **streamlit:** Criação da interface de usuário e publicação da aplicação web.
- **statsmodels:** Modelagem estatística e previsão via suavização exponencial simples.
- **scikit-learn:** Ferramentas de apoio e métricas estatísticas.
- **pytest:** Framework de testes unitários e de integração.
- **anthropic:** SDK nativo para comunicação com modelos Claude.
- **openai:** SDK para comunicação com a API da OpenAI e endpoints compatíveis.

## Viabilidade Financeira

- **Modelos simples e explicáveis:** O uso de média móvel e suavização exponencial elimina a necessidade de infraestrutura cara de servidores dedicados a GPUs ou re-treinamento contínuo.
- **Menos capital parado e menos perda por validade:** A determinação assertiva do ponto de pedido previne estoques inflados, enquanto a priorização FEFO reduz diretamente o descarte de medicamentos refrigerados de alto valor.
- **Caminho para produção:**
  - Migração de SQLite para PostgreSQL gerenciado com esquema relacional normalizado.
  - Substituição da geração simulada por recepção de eventos via API REST (FastAPI) ou protocolo MQTT conectado ao hardware do cofre.
  - Envio de alertas reais via integrações oficiais de WhatsApp Business API ou serviços corporativos de e-mail.
- **Uso econômico de IA:** O modelo de linguagem atua apenas na interpretação de dados já consolidados pelo pipeline. O limite de até 15 perguntas por sessão e o truncamento de mensagens contêm o consumo de tokens e evitam custos imprevistos.

## Limitações Conhecidas

- Todos os eventos de retirada, saldos de lotes e alertas exibidos no protótipo são simulados; não há conexão com hardware físico de cofre nesta versão.
- A persistência usa CSV e SQLite local em vez de banco gerenciado multiusuário.
- Os comunicados ao fornecedor e ao gestor são gerados em formato estruturado para demonstração, sem disparo real por WhatsApp ou e-mail.

## Equipe

| Integrante | Papel |
|---|---|
| [Rafael Boaro](https://github.com/Rafael-Boaro) — Líder Técnico e Engenheiro de Software | Arquitetura da solução em 6 camadas; desenvolvimento, integração e testes de todos os módulos (coleta, tratamento, previsão, reposição, alertas e assistente de IA); coordenação e divisão de tarefas do time |
| Felipe Oliveira | Revisão e aprimoramento do código |
| Renan Azarias | Apresentação do projeto, explicação e gravação dos vídeos |
| Felipe Garcia | Apresentação do projeto, explicação e gravação dos vídeos |

## Licença

Distribuído sob a licença MIT. Consulte [`LICENSE`](LICENSE) para mais informações.
