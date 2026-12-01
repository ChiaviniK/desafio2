# Desafio 2 — Estatística com Python (Enunciados por Base de Dados)

Este guia adapta o **Desafio 2 — Estatística com Python (`pandas` e insights para decisão)** individualmente para cada uma das **8 bases de dados temáticas**. Todos os desafios seguem exatamente os mesmos objetivos de aprendizagem e critérios de avaliação da sessão:

- **Tempo estimado fora da sessão:** 150 a 180 minutos (2h30 a 3h).
- **Ferramentas:** Python (`pandas` + módulo `statistics` ou métodos estatísticos do `pandas`). Gráficos (`matplotlib`, `seaborn` ou `plotly`) são **diferencial** — só entram depois do texto e das tabelas prontos.
- **Regras de ouro (comuns a todos os temas):**
  1. **Organize antes de calcular:** verifique tipos (`df.info()`), valores ausentes (`df.isna().sum()`) e integridade da chave estrangeira (FK) entre a tabela dimensão e a tabela fato.
  2. **Nunca leia uma medida isolada:** combine sempre **tendência central** (média, mediana, moda) com **dispersão** (desvio padrão, variância, amplitude / mín–máx).
  3. **Do número ao insight:** todo insight precisa citar **ao menos duas medidas estatísticas** e terminar com uma **recomendação de decisão** clara que qualquer gestor entenda.

---

## Tema 01 — Estacionamento (Rede ParkTotal)

- **Arquivos:** `vagas.csv` (10.200 linhas) e `movimentacoes.csv` (42.000 linhas)
- **Chave de ligação (FK):** `vaga_id`
- **Cenário de negócio:** A diretoria da Rede ParkTotal quer revisar a política de precificação (`tarifa_hora`) e entender o comportamento de permanência e faturamento nas 51 unidades da rede.

### Missão do Participante
1. **Raio-X e Qualidade dos Dados (Armadilha obrigatória!):**
   - Carregue `vagas.csv` e `movimentacoes.csv`, confira tipos com `df.info()` e valide se todos os `vaga_id` de `movimentacoes` existem em `vagas`.
   - Investigue os valores ausentes em `data_hora_saida`. O que esses registros representam no negócio e qual é o `valor_pago` deles? Explique o que aconteceria com a média de `valor_pago` se você não os filtrasse antes do cálculo.
2. **Análise Estatística (Tendência Central + Dispersão):**
   - Converta `data_hora_entrada` e `data_hora_saida` para datetime e crie a coluna derivada `duracao_min` (apenas para movimentações concluídas). ---- aqui podemos usar IA
   - Calcule **média, mediana, moda, desvio padrão, variância e amplitude (mín/máx)** para:
     - `valor_pago` (geral vs. apenas movimentações finalizadas);
     - `duracao_min`;
     - `tarifa_hora` (em `vagas.csv`).
   - Faça o *merge* com `vagas.csv` por `vaga_id` e compare média, mediana e desvio padrão de `valor_pago` por `tipo_vaga` (`comum`, `idoso`, `pcd`, `moto`, `eletrico`) e por `forma_pagamento`.
3. **Insights e Recomendações de Decisão:**
   - Por que a média de `valor_pago` é consideravelmente maior que a mediana? O que isso diz sobre permanências muito longas (outliers)?
   - Redija **pelo menos 3 insights com recomendação prática** (ex.: estratégia de tarifa para estadias longas, incentivo a meios de pagamento ou alocação de `tipo_vaga`).
4. **Diferencial (Gráfico):** Histograma ou boxplot de `valor_pago` (ou `duracao_min`) mostrando a assimetria da distribuição, com título e eixos identificados.

> [!NOTE]
> **Cola rápida do instrutor (Tema 01):** `data_hora_saida` tem **584 nulos (~1,4%)**, correspondentes a veículos ainda estacionados com `valor_pago = 0.0`. No geral, `valor_pago` tem média R\$ 17,66, mediana R\$ 13,39, desvio padrão R\$ 15,26 e máximo R\$ 173,99 (distribuição Gama assimétrica à direita). Excelente base para trabalhar o conceito de *erro silencioso* do Slide 7!

---

## Tema 02 — Postinho de Saúde (Rede VidaMais Saúde)

- **Arquivos:** `pacientes.csv` (10.500 linhas) e `atendimentos.csv` (42.000 linhas)
- **Chave de ligação (FK):** `paciente_id`
- **Cenário de negócio:** A coordenação clínica da Rede VidaMais Saúde recebeu reclamações sobre demora no atendimento e quer saber se o problema é generalizado ou concentrado em perfis específicos da triagem.

### Missão do Participante
1. **Raio-X e Qualidade dos Dados:**
   - Carregue `pacientes.csv` e `atendimentos.csv`, confira tipos, nulos e integridade referencial de `paciente_id`.
   - Converta `data_nascimento` e `data_hora_chegada` para datas e crie uma coluna de `idade_anos` do paciente.
2. **Análise Estatística (Tendência Central + Dispersão):**
   - Calcule **média, mediana, moda, desvio padrão, variância e amplitude** de `tempo_espera_min` para **toda a base**.
   - Agora quebre o cálculo de `tempo_espera_min` (média, mediana, desvio padrão e máximo) por `nivel_triagem` (`vermelho`, `laranja`, `amarelo`, `verde`, `azul`).
   - Faça o *merge* com `pacientes.csv` e analise a distribuição de `idade_anos` e a relação entre `tempo_espera_min`, `tipo_convenio` (`SUS`, `convenio`, `particular`) e `desfecho` (`alta`, `encaminhado`, `internado`, `nao_compareceu`).
3. **Insights e Recomendações de Decisão:**
   - Por que usar apenas a média geral de `tempo_espera_min` (~63 min) levaria a uma decisão clínica equivocada? (Use o desvio padrão geral vs. por cor da triagem para provar.)
   - Redija **pelo menos 3 insights com recomendação prática** (ex.: dimensionamento de equipe para casos `verde`/`azul`, redução de evasão `nao_compareceu`, ou fluxo prioritário para idosos/crianças).
4. **Diferencial (Gráfico):** Boxplot de `tempo_espera_min` por `nivel_triagem`, evidenciando tanto a mediana quanto a dispersão de cada protocolo.

> [!NOTE]
> **Cola rápida do instrutor (Tema 02):** `tempo_espera_min` geral tem média 63,40 min, mediana 51,00 min, desvio padrão 51,79 min e máximo 358 min. Essa dispersão gigante existe porque mistura os 5 níveis de triagem (`vermelho` ~0 min, `laranja` ~8 min, `amarelo` ~35 min, `verde` ~70 min, `azul` ~150 min). Ótima base para a lição "média sem dispersão esconde metade da história".

---

## Tema 03 — Streaming de Filmes (StreamPlay)

- **Arquivos:** `filmes.csv` (10.300 linhas) e `visualizacoes.csv` (55.000 linhas)
- **Chave de ligação (FK):** `filme_id`
- **Cenário de negócio:** O time de produto e catálogo da StreamPlay quer entender o engajamento real dos assinantes: quanto tempo eles assistem, se concluem os filmes e quais gêneros ou dispositivos retêm mais audiência.

### Missão do Participante
1. **Raio-X e Qualidade dos Dados:**
   - Carregue `filmes.csv` e `visualizacoes.csv`, confira tipos (`concluido` como booleano, datas em `data_hora_inicio`), nulos e integridade de `filme_id`.
   - Verifique também se existe alguma visualização anterior ao `ano_lancamento` do filme (checagem de consistência temporal).
2. **Análise Estatística (Tendência Central + Dispersão):**
   - Calcule **média, mediana, moda, desvio padrão, variância e amplitude** para `duracao_min` (catálogo) e `tempo_assistido_min` (visualizações).
   - Faça o *merge* entre `visualizacoes` e `filmes` por `filme_id` e crie a métrica derivada `pct_assistido = (tempo_assistido_min / duracao_min) * 100`. Calcule tendência central e dispersão de `pct_assistido`.
   - Calcule quantas visualizações cada filme recebe (`groupby('filme_id').size()`) e analise a média, mediana, desvio padrão e máximo de visualizações por título. Compare também `pct_assistido` e taxa de `concluido` por `dispositivo` e `genero`.
3. **Insights e Recomendações de Decisão:**
   - A distribuição de visualizações por filme é equilibrada ou concentrada em poucos sucessos (cauda longa)? Como a diferença entre média e mediana comprova isso?
   - Mesmo com um `pct_assistido` médio elevado, a taxa de conclusão (`concluido == True`) é baixa (~17%). Que decisão de produto ou curadoria de catálogo você recomendaria com base nesses números?
   - Redija **pelo menos 3 insights com recomendação prática**.
4. **Diferencial (Gráfico):** Histograma de `pct_assistido` ou gráfico comparando tempo médio assistido por `dispositivo` / `genero`.

> [!NOTE]
> **Cola rápida do instrutor (Tema 03):** `duracao_min` tem média 129,04 min (dp 31,86); `tempo_assistido_min` tem média 89,89 min, mediana 87,00 min (dp 34,65); apenas ~17% chegam a `concluido == True` (>=90% do filme). A popularidade dos filmes segue distribuição de **Pareto** (poucos filmes concentram muitas views).

---

## Tema 04 — Atendimento ao Cliente (SAC)

- **Arquivos:** `clientes.csv` (10.400 linhas) e `chamados.csv` (42.000 linhas)
- **Chave de ligação (FK):** `cliente_id`
- **Cenário de negócio:** A gerência de Experiência do Cliente (CX) quer reduzir o tempo médio de atendimento sem derrubar a nota de satisfação, avaliando o impacto da resolução no primeiro contato (FCR) e dos canais de atendimento.

### Missão do Participante
1. **Raio-X e Qualidade dos Dados:**
   - Carregue `clientes.csv` e `chamados.csv`, confira `df.info()`, nulos e integridade de `cliente_id`.
   - Verifique a escala de `nota_satisfacao` (mínimo e máximo esperados: 1 a 5) e os valores únicos de `canal`, `motivo` e `segmento`.
2. **Análise Estatística (Tendência Central + Dispersão):**
   - Calcule **média, mediana, moda, desvio padrão, variância e amplitude** de `tempo_atendimento_min` e `nota_satisfacao`.
   - Segmente `nota_satisfacao` e `tempo_atendimento_min` por `resolvido_primeiro_contato` (`True` vs. `False`). Compare as médias, medianas e desvios padrão dos dois grupos.
   - Faça o *merge* com `clientes.csv` por `cliente_id` e compare o desempenho (`tempo_atendimento_min` e `nota_satisfacao`) por `segmento` (`pessoa_fisica`, `pequena_empresa`, `grande_empresa`), por `motivo` (atenção a `cancelamento` e `reclamacao`) e verifique em qual proporção o cliente foi atendido no seu `canal_preferido`.
3. **Insights e Recomendações de Decisão:**
   - Qual é o impacto quantitativo de resolver o chamado no primeiro contato sobre a `nota_satisfacao` e sobre o tempo de atendimento?
   - Redija **pelo menos 3 insights com recomendação prática** para a operação de SAC (ex.: treinamento/roteamento para aumentar FCR, priorização de `grande_empresa` ou alinhamento ao `canal_preferido`).
4. **Diferencial (Gráfico):** Gráfico de barras ou boxplot comparando `nota_satisfacao` entre chamados resolvidos vs. não resolvidos no primeiro contato.

> [!NOTE]
> **Cola rápida do instrutor (Tema 04):** `tempo_atendimento_min` tem média 15,60 min, mediana 13,00 min, dp 11,35 min (máx 101 min — assimétrico à direita). A grande descoberta nos dados é a relação direta: `resolvido_primeiro_contato == True` (53% dos casos) gera `nota_satisfacao` média ~4,3, contra ~2,6 nos não resolvidos!

---

## Tema 05 — Passagens Aéreas

- **Arquivos:** `voos.csv` (10.600 linhas) e `reservas.csv` (55.000 linhas)
- **Chave de ligação (FK):** `voo_id`
- **Cenário de negócio:** A equipe comercial da agência de viagens quer estruturar uma estratégia de precificação e campanhas de compra antecipada, entendendo a variação dos preços pagos e o impacto de cancelamentos/reembolsos.

### Missão do Participante
1. **Raio-X e Qualidade dos Dados:**
   - Carregue `voos.csv` e `reservas.csv`, confira tipos, nulos e integridade de `voo_id`.
   - Atenção ao negócio: verifique a coluna `status` (`confirmada`, `cancelada`, `reembolsada`). Para analisar **receita efetiva**, faz sentido misturar reservas reembolsadas e canceladas com confirmadas? Justifique sua decisão de filtro.
2. **Análise Estatística (Tendência Central + Dispersão):**
   - Calcule **média, mediana, moda, desvio padrão, variância e amplitude** de `valor_pago` no geral e depois segmentado por `classe` (`economica`, `premium`, `executiva`).
   - Faça o *merge* com `voos.csv` por `voo_id` e crie duas colunas derivadas:
     - `antecedencia_dias` = diferença em dias entre `data_hora_partida` e `data_compra`;
     - `duracao_voo_min` = diferença em minutos entre `data_hora_chegada` e `data_hora_partida`.
   - Calcule tendência central e dispersão de `antecedencia_dias` e `capacidade_assentos`, e compare `valor_pago` de quem compra em cima da hora (ex.: ≤ 7 dias) vs. com antecedência (> 30 dias) dentro da mesma `classe`.
3. **Insights e Recomendações de Decisão:**
   - No geral, o desvio padrão de `valor_pago` (R\$ 908,27) é **maior que a própria média** (R\$ 892,36). Explique por que isso acontece usando a segmentação por `classe` e a mediana (R\$ 599,81).
   - Redija **pelo menos 3 insights com recomendação prática** (ex.: campanhas de compra antecipada, política de cancelamento/reembolso ou foco comercial por `companhia_aerea` / `classe`).
4. **Diferencial (Gráfico):** Boxplot de `valor_pago` por `classe` (mostrando por que a média geral não representa nenhuma classe isoladamente).

> [!NOTE]
> **Cola rápida do instrutor (Tema 05):** `valor_pago` geral tem média R\$ 892,36, mediana R\$ 599,81, dp R\$ 908,27 e máximo R\$ 5.987,15. Os dados têm um efeito real de `antecedencia_dias` encarecendo compras de última hora (`fator_antecedencia = 1 + 1/(dias + 3)`), além de 12% das reservas estarem `cancelada` (8%) ou `reembolsada` (4%).

---

## Tema 06 — Serviço Meteorológico (Rede Internacional)

- **Arquivos:** `estacoes.csv` (10.050 linhas) e `leituras.csv` (62.000 linhas)
- **Chave de ligação (FK):** `estacao_id`
- **Cenário de negócio:** Uma rede internacional de monitoramento climático precisa gerar um boletim estatístico para calibrar alertas de eventos extremos (calor/frio, chuva forte e rajadas de vento) em 15 países.

### Missão do Participante
1. **Raio-X e Qualidade dos Dados:**
   - Carregue `estacoes.csv` e `leituras.csv`, confira tipos, nulos e integridade de `estacao_id`.
   - Verifique as faixas de valores de `temperatura_c`, `umidade_pct`, `precipitacao_mm`, `velocidade_vento_kmh` e `pressao_hpa` para checar se há valores fisicamente impossíveis ou outliers extremos.
2. **Análise Estatística (Tendência Central + Dispersão):**
   - Calcule **média, mediana, moda, desvio padrão, variância e amplitude** para `temperatura_c`, `precipitacao_mm`, `velocidade_vento_kmh` e `pressao_hpa`.
   - Investigue `precipitacao_mm`: compare as estatísticas considerando **todas as leituras** vs. **apenas leituras com chuva (`precipitacao_mm > 0`)**.
   - Faça o *merge* com `estacoes.csv` por `estacao_id` e compare a média e o desvio padrão de `temperatura_c` por `pais` e por faixa de latitude (ex.: tropical `|latitude| <= 23.5` vs. temperada/alta `|latitude| > 23.5`).
3. **Insights e Recomendações de Decisão:**
   - A mediana de `precipitacao_mm` é **0,0 mm**, enquanto o máximo chega a **58,4 mm**. Por que um alerta de enchente ou dimensionamento de drenagem nunca poderia ser baseado na média ou mediana geral de chuva?
   - Conectando com a aula: quais países ou faixas de latitude apresentam maior **desvio padrão** de temperatura ou maiores rajadas de `velocidade_vento_kmh` (máx 97,7 km/h)? Que recomendação operacional você faria para alertas meteorológicos ou manutenção de sensores?
   - Redija **pelo menos 3 insights com recomendação prática**.
4. **Diferencial (Gráfico):** Histograma de `velocidade_vento_kmh` (evidenciando a cauda de rajadas) ou boxplot de `temperatura_c` por faixa de latitude / país.

> [!NOTE]
> **Cola rápida do instrutor (Tema 06):** `precipitacao_mm` é 0,0 em ~88% das linhas (mediana 0,0, média 0,72, dp 2,85, máx 58,4 mm). `temperatura_c` varia de -9,2 °C a 39,7 °C (média 16,09 °C, dp 8,13 °C) e tem relação direta com `|latitude|`, hora do dia e sazonalidade. `velocidade_vento_kmh` tem média 11,97, mediana 10,10 e máx 97,7 km/h.

---

## Tema 07 — Telemetria Esportiva (Simulador Online)

- **Arquivos:** `pilotos.csv` (10.800 linhas) e `voltas.csv` (55.000 linhas)
- **Chave de ligação (FK):** `piloto_id`
- **Cenário de negócio:** A direção esportiva de uma liga de automobilismo virtual quer avaliar desempenho, consistência de ritmo (desvio padrão de volta) e gestão de combustível para ajustar regras de pit-stop e balanceamento de categorias.

### Missão do Participante
1. **Raio-X e Qualidade dos Dados:**
   - Carregue `pilotos.csv` e `voltas.csv`, confira `df.info()`, nulos e integridade de `piloto_id`.
   - Verifique quantas corridas (`corrida_id`) e quantos pilotos únicos existem, e confira os limites de `numero_volta` (1 a 50) e `combustivel_restante_pct` (0% a 100%).
2. **Análise Estatística (Tendência Central + Dispersão):**
   - Calcule **média, mediana, moda, desvio padrão, variância e amplitude** para `tempo_volta_seg`, `velocidade_media_kmh` e `combustivel_restante_pct`.
   - Observe a comparação entre média e mediana de `tempo_volta_seg`: a distribuição é simétrica ou assimétrica? O que isso significa em relação a outros indicadores?
   - Investigue o risco de pane seca: calcule média, mediana e desvio padrão de `combustivel_restante_pct` por faixa de volta (ex.: voltas 1–15, 16–35, 36–50) e conte quantas voltas chegam a `combustivel_restante_pct == 0.0` (ou `< 5%`).
   - Faça o *merge* com `pilotos.csv` por `piloto_id` e compare desempenho e **consistência (desvio padrão de `tempo_volta_seg`)** por `categoria` (`kart`, `formula_sim`, `stock_sim`, `rally_sim`) ou entre as equipes com mais voltas registradas.
3. **Insights e Recomendações de Decisão:**
   - Na telemetria, um piloto com média de 75s e desvio padrão de 2s é melhor ou pior do que outro com média de 75s e desvio padrão de 10s? Como isso se reflete nos seus números da base?
   - Redija **pelo menos 3 insights com recomendação prática** (ex.: janela recomendada de pit-stop/abastecimento, critérios de seleção de pilotos por consistência ou ajustes por categoria).
4. **Diferencial (Gráfico):** Histograma de `tempo_volta_seg` (mostrando a curva aproximadamente normal) ou gráfico da média de `combustivel_restante_pct` ao longo do `numero_volta`.

> [!NOTE]
> **Cola rápida do instrutor (Tema 07):** `tempo_volta_seg` é quase perfeitamente simétrica (média 75,04 s, mediana 75,02 s, dp 8,33 s, de 50,0 s a 111,97 s) — ótimo contraponto didático às bases assimétricas! `combustivel_restante_pct` tem dp altíssimo (27,12%) porque cai linearmente com `numero_volta` até zerar (0,0%) nas voltas finais.

---

## Tema 08 — Festival de Música (Produtora de Eventos)

- **Arquivos:** `atracoes.csv` (10.100 linhas) e `ingressos_vendidos.csv` (55.000 linhas)
- **Chave de ligação (FK):** `atracao_id`
- **Cenário de negócio:** A produtora de eventos (com 48 edições de festivais entre 2019 e 2026) quer otimizar o mix de ingressos (`pista` vs. `vip`/`camarote`), os canais de venda e o calendário de abertura de lotes.

### Missão do Participante
1. **Raio-X e Qualidade dos Dados:**
   - Carregue `atracoes.csv` e `ingressos_vendidos.csv`, confira tipos, nulos e integridade de `atracao_id`.
   - Converta `dia_apresentacao` e `data_hora_venda` para datetime e confirme se há alguma venda registrada após o dia do show (consistência temporal).
2. **Análise Estatística (Tendência Central + Dispersão):**
   - Calcule **média, mediana, moda, desvio padrão, variância e amplitude** de `valor` dos ingressos no geral e segmentado por `tipo_ingresso` (`pista`, `pista_premium`, `vip`, `camarote`).
   - Faça o *merge* com `atracoes.csv` por `atracao_id` e crie a coluna derivada `antecedencia_compra_dias = (dia_apresentacao - data_hora_venda).dt.days`. Calcule tendência central e dispersão de `antecedencia_compra_dias`.
   - Analise o volume de ingressos vendidos por atração (`groupby('atracao_id').size()`) e compare faturamento/ticket médio por `palco`, `genero_musical` e `canal_venda`.
3. **Insights e Recomendações de Decisão:**
   - Por que o ticket médio geral (R\$ 372,11) é tão distante da mediana (R\$ 227,56) e tem desvio padrão quase igual à média (R\$ 356,96)? Qual o risco de planejar a receita de um novo festival usando apenas o ticket médio geral?
   - O público compra ingressos com muita antecedência ou perto da data do show? E as vendas estão distribuídas igualmente entre as atrações ou concentradas em poucos *headliners*?
   - Redija **pelo menos 3 insights com recomendação prática** (ex.: estratégia de lotes antecipados, mix de setores VIP/camarote, investimento em canais digitais `site`/`app` vs. `bilheteria_fisica`).
4. **Diferencial (Gráfico):** Boxplot de `valor` por `tipo_ingresso` ou histograma de `antecedencia_compra_dias`.

> [!NOTE]
> **Cola rápida do instrutor (Tema 08):** `valor` tem média R\$ 372,11, mediana R\$ 227,56, dp R\$ 356,96 (de R\$ 80,02 a R\$ 1.999,98), pois `pista` representa 55% do volume enquanto `camarote` (7%) chega a R\$ 2.000. A demanda por atração segue **Pareto** (concentrada em poucas atrações) e `antecedencia_compra_dias` segue distribuição exponencial (média ~25 dias).
