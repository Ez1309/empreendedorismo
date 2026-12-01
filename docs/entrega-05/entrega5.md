# Trabalho de Empreendedorismo - Entrega 5: Consolidação Final, Viabilidade e Formalização Simulada

## 1. Identificação do Grupo e Links Oficiais

| Nome do Empreendimento | Link do Repositório | Link do MVP (Deploy) | Vídeo Pitch (YouTube) |
|---|---|---|---|
| Acomoda UFLA | https://github.com/Ez1309/empreendedorismo | https://ez1309.github.io/empreendedorismo/ | https://youtu.be/E4nFfoEcATo |

| Integrantes | Usuário no GitHub | Papel Principal na Entrega 5 |
|---|---|---|
| Ezequiel Dominguez Santos | [@Ez1309](https://github.com/Ez1309) | Pente-fino, Viabilidade Técnica/Operacional, PI de Software, Licenças, Uso de IA e Consolidação LaTeX/PDF |
| Lucas Emanuel Neves de Sousa | [@lucasensousa](https://github.com/lucasensousa) | Formalização Empresarial Simulada (LTDA, Societário, CNAEs, Abertura, Contrato Social e Acordo de Fundadores) |
| Nicolas Matheus Lima Oliveira | [@nicolas-mtheus](https://github.com/nicolas-mtheus) | Pesquisa de Marca (INPI), Inventário de Dados/LGPD, Privacidade/Ética e Slides do Pitch |
| Anthony Jose da Silva | [@AnthonyJSilva03](https://github.com/AnthonyJSilva03) | Evidências reais do MVP, Viabilidade Mercadológica/Financeira, Tributação, 1ª Operação Comercial, Go-to-Market, Métricas e Riscos |

---

## 2. Análise de Viabilidade

### 2.1. Viabilidade Mercadológica (Tópico 21 do Relatório)

A viabilidade mercadológica do **Acomoda UFLA** foi dimensionada a partir dos dados institucionais da Universidade Federal de Lavras (Painéis UFLA) e do IBGE levantados na Entrega 1, combinados às evidências empíricas coletadas na Entrega 2, que confirmaram falhas graves de transparência financeira (100% dos entrevistados relataram "contas invisíveis") e alta dificuldade na busca por moradia (nota média de $4,43/5,0$).

| Nível de Mercado | Definição no Contexto do Projeto | Dimensionamento Estimado | Base de Cálculo e Premissas |
|---|---|---|---|
| **TAM** (*Total Addressable Market*) | Mercado total de estudantes universitários migrantes em cidades universitárias de porte médio em Minas Gerais (Lavras, Viçosa, São João del-Rei, Alfenas e Ouro Preto) e ecossistema local de serviços. | **~45.000 estudantes migrantes** + **~2.500 comércios locais** no entorno dos campi | Replicabilidade do modelo de portal hiperlocal para outras IFES mineiras com forte fluxo migratório estudantil. |
| **SAM** (*Serviceable Available Market*) | Mercado endereçável em **Lavras/MG (UFLA)**: estudantes migrantes dependentes do mercado privado de moradia e comércios/serviços do entorno do campus. | **6.864 estudantes migrantes** (demanda recorrente) + **~1.135 novos calouros/semestre** + **~350 comércios locais B2B** | Dos **7.207 estudantes migrantes** matriculados na UFLA, apenas **343** são atendidos pela Moradia Universitária pública (~$4,8\%$), restando 6.864 no mercado privado. |
| **SOM** (*Serviceable Obtainable Market* — Ano 1) | Parcela realista capturável nos primeiros 12 meses de operação focada na UFLA. | **350 a 500 estudantes ativos/semestre** ($10\%$ a $15\%$ do fluxo semestral de busca) e **12 a 20 anunciantes B2B recorrentes** | Adoção orgânica via grupos de calouros (SISU/PAS), Centros Acadêmicos e QR Codes no campus, convertendo ~$3,5\%$ a $6\%$ dos comércios-alvo locais. |

**Demanda B2B hiperlocal:** Como a plataforma é 100% gratuita para estudantes (1º Pivô, Seção 6.4), a captura de valor ocorre junto a negócios de Lavras que dependem diretamente do público universitário nos picos de mudança e início de semestre — como provedores de internet fibra, fretes e mudanças, restaurantes/marmitarias, lavanderias, papelarias e academias. Para esses anunciantes, o portal oferece segmentação geográfica e demográfica qualificada (estudantes em fase de instalação na cidade) a um custo mensal substancialmente inferior ao de mídias tradicionais locais.

### 2.2. Viabilidade Técnica (Tópico 22 do Relatório)

A viabilidade técnica do **Acomoda UFLA** foi comprovada diretamente pela construção e publicação do MVP funcional em ambiente público. Para validar a proposta de valor sem desperdício de tempo com infraestrutura complexa, o grupo optou por uma arquitetura **SPA (*Single Page Application*) exclusivamente frontend em React 19, Vite 8 e Tailwind CSS**, operando sem backend dinâmico e consumindo um contrato de dados estruturado (`frontend/src/data/vagas_mock.json`).

Os principais fatores que sustentam a viabilidade técnica são:
- **Baixa complexidade e custo zero de infraestrutura:** A compilação estática (`npm run build`) gera o pacote otimizado em menos de 2 segundos e é publicada automaticamente no **GitHub Pages** via pipeline de CI/CD (`.github/workflows/deploy.yml`), garantindo disponibilidade imediata em dispositivos móveis e desktops.
- **Adequação às competências da equipe:** Os quatro integrantes são estudantes de Sistemas de Informação com domínio de tecnologias web, versionamento em Git/GitHub e componentes modulares, o que permitiu desenvolver e integrar filtros, ordenação e interface em paralelo.
- **Evolução incremental prevista:** Como a interface já consome os anúncios por meio de um contrato de dados bem definido e desacoplado (`useVagas.js`), uma eventual evolução para ambiente comercial exigiria apenas substituir a leitura do arquivo JSON por chamadas a uma API REST conectada a um banco de dados relacional (como previsto no planejamento técnico da Entrega 3), preservando a camada visual e a lógica de negócio já validadas.

### 2.3. Viabilidade Operacional (Tópico 23 do Relatório)

A viabilidade operacional avalia se a equipe consegue manter o serviço funcionando no dia a dia com os recursos e o tempo disponíveis. Considerando que os quatro fundadores conciliam o projeto com a graduação na UFLA, a operação do **Acomoda UFLA** foi desenhada para ser **enxuta e de baixa fricção**:

- **Modelo *self-service* sem intermediação manual:** O sistema não atua como imobiliária nem intermedeia negociações, visitas ou pagamentos. O próprio estudante filtra as vagas e aciona diretamente o responsável pelo imóvel via WhatsApp (`wa.me`), eliminando a necessidade de equipe de atendimento em tempo integral.
- **Divisão clara de papéis e carga horária compatível:** Conforme formalizado no Acordo de Fundadores (Apêndice B), cada sócio assume uma frente específica (Tecnologia/Produto, Operações/Societário, Design/Dados e Comercial/Financeiro), com dedicação estimada de 8 horas semanais na rotina normal.
- **Alinhamento à sazonalidade acadêmica:** A demanda por moradia em Lavras concentra-se em dois picos principais por ano (início de cada semestre letivo e chamadas do SISU/PAS). Isso permite que a equipe concentre esforços de divulgação, moderação de anúncios e prospecção de comércios locais nesses períodos, mantendo rotinas leves de manutenção técnica e moderação assíncrona (via canal de denúncia) no restante do semestre.

### 2.4. Viabilidade Financeira Inicial (Tópico 24 do Relatório)

A estrutura financeira do **Acomoda UFLA** foi projetada para manter a operação extremamente enxuta (*bootstrapping*), aproveitando o custo zero de infraestrutura do MVP na fase de validação e escalando os gastos apenas conforme a entrada de receita B2B recorrente.

#### Investimento inicial (pré-operacional) vs. custos operacionais mensais

Em coerência com a Seção 3.2 (Capital Social simulado de **R\$ 4.000,00**) e a Seção 3.4 (abertura em Lavras/MG), os desembolsos dividem-se em custos pontuais de formalização e custos fixos mensais:

| Categoria de Custo | Fase MVP Atual (Acadêmica) | Fase Operação Comercial (Ano 1) | Observação e Destinação |
|---|---:|---:|---|
| **Investimento Inicial (CAPEX / Abertura — pontual)** | **R\$ 0,00** | **R\$ 685,00** *(único)* | Taxa JUCEMG (~R\$ 220), Certificado Digital e-CPF A1 (~R\$ 160), taxas municipais/alvará em Lavras (~R\$ 120) e registro de software no INPI (~R\$ 185, Seção 4.2). Coberto pelo capital social, restando **R\$ 3.315,00** de reserva de caixa. |
| Contabilidade online (ME / Simples Nacional) | R\$ 0,00 | R\$ 189,00/mês | Escrituração fiscal, apuração do DAS, folha/Fator R e obrigações acessórias. |
| Infraestrutura em nuvem (Supabase + hospedagem) | R\$ 0,00 | R\$ 60,00/mês | Média anual considerando camada gratuita nos meses iniciais e plano pago para banco PostgreSQL/Storage. |
| Domínio `.com.br` (`acomodaufla.com.br`) | R\$ 0,00 | R\$ 4,00/mês | Referente ao registro anual de R\$ 40,00 no Registro.br rateado mensalmente. |
| Marketing local e materiais gráficos | R\$ 0,00 | R\$ 97,00/mês | Impressão de cartazes com QR Code para RU/CAS e ações de divulgação nos picos SISU/PAS. |
| **Total de Custo Fixo Mensal (OPEX Fixo)** | **R\$ 0,00/mês** | **R\$ 350,00/mês** | **R\$ 4.200,00/ano** (antes de retirada de pró-labore, conforme Cláusula 6ª do Contrato Social). |

#### Análise do Ponto de Equilíbrio (*Break-even*)

Considerando o **ticket médio B2B ponderado de R\$ 110,00/mês** (Seção 5.2), a tributação inicial de **$6,0\%$** no Simples Nacional (Anexo III, Seção 5.1) e tarifa média de **$1,5\%$** de cobrança via Pix/boleto:

- **Receita unitária média por anunciante:** $\text{R\$ } 110,00/\text{mês}$
- **Deduções variáveis por anunciante:** $\text{R\$ } 6,60\text{ (DAS } 6\%) + \text{R\$ } 1,65\text{ (tarifa } 1,5\%) = \text{R\$ } 8,25/\text{mês}$
- **Margem de contribuição unitária:** $\text{R\$ } 110,00 - \text{R\$ } 8,25 = \mathbf{\text{R\$ } 101,75/\text{mês}}$ ($92,5\%$)

$$\text{Ponto de Equilíbrio Operacional} = \frac{\text{Custo Fixo Mensal}}{\text{Margem de Contribuição Unitária}} = \frac{350,00}{101,75} \approx 3,44 \implies \mathbf{4\text{ anunciantes ativos/mês}}$$

Com apenas **4 comércios locais assinantes**, a receita bruta mensal atinge **R\$ 440,00**, cobrindo integralmente os tributos (R\$ 26,40), tarifas (R\$ 6,60) e custos fixos (R\$ 350,00), com superávit operacional de **R\$ 57,00/mês**. Caso a sociedade opte futuramente por instituir pró-labore de 1 salário mínimo para um administrador (estimado em ~R\$ 1.800,00/mês com encargos previdenciários, totalizando R\$ 2.150,00/mês de custo fixo), o ponto de equilíbrio passa a ser de **22 anunciantes ativos/mês**.

---

## 3. Formalização Empresarial Simulada

> ⚠️ **AVISO:** toda a Seção 3 e os Apêndices A e B têm finalidade **exclusivamente acadêmica e simulada**. Nenhum documento foi protocolado na JUCEMG, na Receita Federal ou na Prefeitura de Lavras, e nenhum possui valor jurídico. Nomes de sócios aparecem apenas para identificar o grupo; CPFs, RGs e endereços são fictícios.

### 3.1. Formalização Empresarial Simulada e Estrutura Escolhida (Tópicos 25 e 26 do Relatório)

#### Tópico 25 — Visão geral da formalização simulada

Nesta etapa, o grupo simulou a transformação do projeto acadêmico **Acomoda UFLA** em uma empresa legalmente constituída. O exercício responde a quatro perguntas: (i) qual tipo de empresa comporta os quatro fundadores; (ii) como o capital e o controle seriam divididos; (iii) quais atividades econômicas (CNAEs) a empresa poderia exercer; e (iv) quais passos seriam necessários para abri-la em Lavras/MG.

As premissas da simulação são:

| Item | Definição simulada |
|---|---|
| Nome empresarial | **Acomoda UFLA LTDA**  |
| Natureza jurídica | Sociedade Empresária Limitada (LTDA) |
| Porte / regime | Microempresa (ME), optante pelo Simples Nacional |
| Sede | Lavras/MG (endereço fictício) |
| Sócios | 4 fundadores, 25% do capital cada |
| Atividade central | Plataforma digital de anúncios de moradia estudantil, financiada por publicidade B2B hiperlocal |
| Produtos jurídicos da etapa | Contrato Social (Apêndice A) e Acordo de Fundadores (Apêndice B) |

#### Tópico 26 — Estrutura empresarial escolhida e justificativa

A escolha recai sobre a **Sociedade Empresária Limitada (LTDA), enquadrada como Microempresa (ME) no Simples Nacional**. As alternativas analisadas foram:

| Alternativa | Sócios permitidos | Responsabilidade do titular | Adequação ao Acomoda UFLA |
|---|---|---|---|
| **MEI** | Apenas 1 titular; não admite sócio | Ilimitada (confunde-se com o patrimônio pessoal) | ❌ Inviável: somos 4 fundadores, e as atividades de portal, software e publicidade não constam entre as permitidas ao MEI. O teto de faturamento anual (R\$ 81 mil) também limita o crescimento. |
| **Empresário Individual (EI)** | Apenas 1 titular | Ilimitada | ❌ Inviável: um único titular e nenhuma proteção patrimonial. |
| **SLU** (Sociedade Limitada Unipessoal) | Apenas 1 sócio | Limitada ao capital | ❌ Inviável: foi criada para um único sócio (Lei nº 13.874/2019). |
| **Sociedade Anônima (S.A.)** | 2 ou mais acionistas | Limitada às ações | ❌ Desproporcional: exige estrutura de governança, publicações e custo incompatíveis com uma startup em fase inicial. |
| **Inova Simples** (art. 65-A da LC 123/2006) | Regime facilitado para empresas que testam um modelo de negócio inovador | Depende do tipo societário adotado | ⚠️ Possível como etapa inicial: abertura simplificada e limite de receita bruta de R\$ 81 mil/ano, mas com prazo máximo de enquadramento e necessidade de migração posterior. |
| **LTDA (ME / Simples Nacional)** | 2 ou mais sócios | **Limitada ao valor das quotas** (art. 1.052 do Código Civil) | ✅ **Escolhida.** |

**Por que a LTDA é a melhor opção:**

1. **Comporta os quatro sócios** em partes iguais, o que reflete a divisão real de trabalho do grupo.
2. **Protege o patrimônio pessoal.** A responsabilidade de cada sócio fica restrita ao valor de suas quotas, desde que o capital esteja integralizado. Isso importa porque a plataforma intermedeia anúncios de terceiros e está sujeita a riscos como anúncios falsos e golpes.
3. **Permite o Simples Nacional.** Uma ME pode ter receita bruta anual de até R\$ 360 mil (LC 123/2006), faixa compatível com os cenários de receita do Ano 1 (Tópico 34), e recolhe os tributos em guia única (DAS).
4. **Aceita os CNAEs pretendidos** (Tópico 28), inclusive o de portais de internet (6319-4/00), que não é permitido ao MEI.
5. **Facilita a futura captação e a entrada ou saída de sócios** por simples cessão de quotas, com regras já previstas no Acordo de Fundadores.

**Sobre o Inova Simples:** o grupo o considera uma alternativa válida para a fase de testes do modelo de negócio, por simplificar a abertura. A opção direta pela LTDA/ME, porém, evita uma migração posterior de regime. Ela também consolida desde o início a sociedade, a cessão da propriedade intelectual (Tópico 31) e o Acordo de Fundadores. Se a empresa fosse aberta antes de qualquer receita, o Inova Simples deveria ser reavaliado.

**Enquadramento no Simples Nacional:** não identificamos vedação do art. 17 da LC 123/2006 para a estrutura proposta (sócios pessoas físicas, sem participação em outras empresas e sem atividade vedada). A definição entre o **Anexo III** e o **Anexo V** (Fator R) é tratada no Tópico 34.

---

### 3.2. Quadro Societário e Capital Social Simulado (Tópico 27 do Relatório)

#### Capital social e quotas

O capital social simulado é de **R\$ 4.000,00**, dividido em **4.000 quotas de R\$ 1,00**, integralizado **à vista, em moeda corrente nacional**, no ato da constituição. O Código Civil proíbe que o capital da LTDA seja integralizado com prestação de serviços (art. 1.055, § 2º). Por isso, o trabalho de desenvolvimento dos fundadores **não** compõe o capital. Esse trabalho é regulado pelo Acordo de Fundadores (Apêndice B) e pela cessão de propriedade intelectual.

| Sócio | GitHub | Quotas | Participação | Capital (R\$) | Integralização | Área de atuação |
|---|---|---:|---:|---:|---|---|
| Ezequiel Dominguez Santos | @Ez1309 | 1.000 | 25% | 1.000,00 | Moeda corrente, à vista | Tecnologia e Produto |
| Lucas Emanuel Neves de Sousa | @lucasensousa | 1.000 | 25% | 1.000,00 | Moeda corrente, à vista | Jurídico-societário e Operações |
| Nicolas Matheus Lima Oliveira | @nicolas-mtheus | 1.000 | 25% | 1.000,00 | Moeda corrente, à vista | Dados, Privacidade e Design/UX |
| Anthony Jose da Silva | @AnthonyJSilva03 | 1.000 | 25% | 1.000,00 | Moeda corrente, à vista | Comercial e Financeiro |
| **Total** | | **4.000** | **100%** | **4.000,00** | | |

> O valor de R\$ 4.000,00 é simbólico e cobre as despesas iniciais de abertura e operação enxuta, já que o MVP roda a custo zero (Tópico 22). O capital efetivo seria dimensionado com a estrutura de custos do Tópico 24.

#### Administração

- **Modelo adotado:** administração **exercida pelos quatro sócios**, cada um com atribuição por área (tabela acima). Atos do dia a dia dentro da própria área podem ser praticados individualmente.
- **Atos que exigem assinatura de dois administradores:** contratos de valor relevante, oneração ou venda de ativos, contratação de empregados e acesso a contas bancárias acima do limite definido em ata.
- **Representação perante terceiros e órgãos públicos:** **Lucas** como administrador de referência para atos societários e registrais, por conduzir a formalização. Isso não o torna controlador: todos mantêm 25% e igual poder de voto.
- **Pró-labore:** não há pró-labore na fase pré-receita. A remuneração mensal dos administradores só começa quando a receita do Ano 1 atingir o ponto de equilíbrio (Tópico 24). Quando houver, será de ao menos um salário mínimo por administrador, com o INSS correspondente, e esse valor influencia o Fator R (Tópico 34).
- **Lucros:** distribuídos proporcionalmente às quotas, após constituição das reservas deliberadas pelos sócios.

#### Deliberações

Com quatro sócios de 25%, qualquer decisão ordinária ou alteração do contrato social depende de **mais da metade do capital social** (art. 1.076 do Código Civil, com redação dada pela Lei nº 14.451/2022), o que, na nossa divisão societária, equivale na prática a **pelo menos três votos (75%)**. O risco dessa estrutura é o **empate de $2 \times 2$**. Por isso o Acordo de Fundadores (Apêndice B, cláusula 7) prevê um procedimento de resolução de impasses.

---

### 3.3. Objeto Social e Pesquisa de CNAEs (Tópico 28 do Relatório)

Os códigos foram pesquisados conforme a classificação **CNAE-Subclasses 2.3 (CONCLA/IBGE)**.

| Papel | CNAE | Descrição oficial | Por que se aplica ao Acomoda UFLA | Observação tributária |
|---|---|---|---|---|
| **Principal** | **6319-4/00** | Portais, provedores de conteúdo e outros serviços de informação na internet | A plataforma é um portal de anúncios de moradia. Esse CNAE compreende a operação de portais de internet e a disponibilização de página de publicidade na internet. | Sujeito ao Fator R (Anexo III ou V). Não permitido ao MEI. |
| Secundário 1 | **6203-1/00** | Desenvolvimento e licenciamento de programas de computador não customizáveis | O produto é um software próprio (SPA React), com possível licenciamento futuro, inclusive para outras universidades. | Fator R: confirmar com contador. |
| Secundário 2 | **7319-0/03** | Marketing direto | Cobre ações de marketing e divulgação segmentada para comércios locais. | Anexo III; não sujeito ao Fator R. Não permitido ao MEI. |
| Secundário 3 | **7319-0/99** | Outras atividades de publicidade não especificadas anteriormente | Abrange a venda de espaços publicitários e destaques B2B hiperlocais que não se enquadram nos demais códigos. | Confirmar anexo com contador. |

**CNAEs analisados e descartados:**

- **6821-8/01 e 6821-8/02 (corretagem imobiliária):** descartados de propósito. O Acomoda UFLA **não intermedeia contratos nem cobra comissão**; apenas publica anúncios e leva o estudante ao contato direto no WhatsApp. Declarar atividade de corretagem contradiria os Termos de Uso (Apêndice C) e poderia atrair exigências do sistema COFECI/CRECI.
- **6201-5/01 (desenvolvimento de programas sob encomenda):** descartado por ora, pois o modelo não é vender software customizado a clientes. Pode ser incluído se surgir demanda de adaptação para terceiros.
- **6311-9/00 (tratamento de dados, provedores de aplicação e hospedagem):** mantido como possibilidade futura, caso a empresa passe a oferecer a plataforma como serviço (SaaS) a terceiros.

**Redação do Objeto Social (simulada):**

> A sociedade tem por objeto: (a) a operação de portal e plataforma digital de divulgação de anúncios de moradia estudantil e de conteúdo de informação na internet, sem intermediação, corretagem ou participação em contratos de locação; (b) o desenvolvimento e o licenciamento de programas de computador não customizáveis; (c) a prestação de serviços de marketing direto; e (d) a comercialização de espaços publicitários em meio digital e outras atividades de publicidade não especificadas anteriormente.

---

### 3.4. Fluxo Pesquisado para Abertura da Empresa em Lavras/MG (Tópico 29 do Relatório)

Fluxo pesquisado nos portais da **JUCEMG**, da **Redesim** (Gov.br) e da **Prefeitura Municipal de Lavras**. O processo é digital e começa pelo Portal de Serviços da JUCEMG, com login Gov.br.

| # | Etapa | Órgão / sistema | O que fazer | Resultado |
|---|---|---|---|---|
| 1 | **Consulta Prévia de Viabilidade** | JUCEMG / Redesim | Acessar o Portal de Serviços com a conta Gov.br e abrir uma nova viabilidade. Informar o nome empresarial (*Acomoda UFLA LTDA*), o endereço em Lavras e os CNAEs. O sistema verifica se o nome está disponível e se a atividade pode ser exercida naquele endereço, junto à Prefeitura. | **Protocolo de viabilidade** (número único) |
| 2 | **DBE (Documento Básico de Entrada)** | Receita Federal, via Redesim | Preencher o DBE com os dados da empresa e dos sócios, informando o protocolo da etapa 1. | Protocolo do DBE |
| 3 | **Contrato Social e registro** | JUCEMG (Registro Digital) | Elaborar o Contrato Social (o modelo padrão da JUCEMG é facultativo; ver Apêndice A), assiná-lo digitalmente pelos sócios com Gov.br e enviá-lo pelo "Registro Digital". | Processo em análise na Junta |
| 4 | **CNPJ e NIRE** | JUCEMG / Receita Federal | Após o deferimento, a empresa recebe o **NIRE** (registro na Junta) e o **CNPJ**. | Empresa constituída |
| 5 | **Inscrição Municipal e Alvará** | Prefeitura de Lavras | Obter a Inscrição Municipal (cadastro de prestador de serviços de ISS) e regularizar o Alvará de Funcionamento. | Inscrição municipal e licença |
| 6 | **Simples Nacional e NFS-e** | Portal do Simples Nacional / Prefeitura de Lavras | Optar pelo Simples Nacional e solicitar o credenciamento para emitir a NFS-e. | Empresa no Simples; apta a emitir nota |

**Pontos de atenção:**

- **Alvará e baixo risco.** A Lei da Liberdade Econômica (Lei nº 13.874/2019) dispensa ou simplifica o licenciamento prévio de atividades de baixo risco. A atividade do Acomoda UFLA é digital, sem atendimento ao público e sem estoque, o que a aproxima dessa categoria. A classificação de risco e a regra para uso de endereço residencial ou de escritório virtual devem ser **confirmadas com a Prefeitura de Lavras** na consulta de viabilidade, pois dependem do zoneamento e da adesão do município ao programa *Redesim + Livre*, da JUCEMG.
- **Opção pelo Simples Nacional.** Para empresas recém-abertas, a opção deve ser feita no prazo de até **30 dias** contados do último deferimento de inscrição (municipal ou estadual, quando exigidas) e dentro de 180 dias da abertura do CNPJ.
- **NFS-e.** A Prefeitura de Lavras comunicou que, a partir de 01/01/2026, as notas fiscais de serviço eletrônicas seguem o **padrão nacional**. O credenciamento exige inscrição municipal ativa e, em alguns casos, certificado digital. A emissão simulada da primeira nota está no Tópico 36.
- **Custos de abertura:** taxa de registro na JUCEMG (conforme tabela vigente), certificado digital e honorários/taxas municipais, quantificados em **R\$ 685,00** na estrutura inicial (Tópico 24).
- **Nome empresarial e sigla "UFLA".** A adoção definitiva do nome empresarial *Acomoda UFLA LTDA* na consulta de viabilidade da JUCEMG e perante o INPI depende de verificação de disponibilidade e de eventual autorização institucional para uso da sigla da universidade, conforme analisado no **Tópico 30** (podendo ser adotada razão social alternativa, como *Acomoda Campus Tecnologia LTDA*, em caso de operação comercial real).
- **Ordem prática.** Todas as etapas devem ocorrer **depois** da assinatura do Acordo de Fundadores (Apêndice B), para que vesting, cessão de PI e regras de saída já estejam valendo quando a empresa passar a existir.

#### Fontes e referências normativas desta seção

- Código Civil (Lei nº 10.406/2002), arts. 997, 1.052 a 1.087 (com alterações da Lei nº 14.451/2022).
- Lei Complementar nº 123/2006 (Estatuto da ME/EPP e Simples Nacional), arts. 3º, 17 e 65-A; Lei Complementar nº 182/2021 (Marco Legal das Startups).
- Lei nº 13.874/2019 (Declaração de Direitos de Liberdade Econômica).
- Lei nº 11.598/2007 (Redesim).
- Lei nº 9.609/1998 (Lei do Software), em conexão com a cessão de PI.
- CONCLA/IBGE — busca online de CNAE: <https://concla.ibge.gov.br/busca-online-cnae.html>
- JUCEMG — Solicitar abertura de uma empresa: <https://jucemg.mg.gov.br/servicos/14/SOLICITAR+ABERTURA+DE+UMA+EMPRESA>
- Governo de Minas — Consultar viabilidade: <https://www.mg.gov.br/servico/consultar-viabilidade>
- Gov.br — Redesim: <https://www.gov.br/empresas-e-negocios/pt-br/redesim>
- Prefeitura Municipal de Lavras: <https://www.lavras.mg.gov.br>

---

## 4. Propriedade Intelectual, Tecnologia e LGPD

### 4.1. Marca e Propriedade Intelectual (Tópico 30 do Relatório)

#### Metodologia e escopo da pesquisa de anterioridade no INPI

Para avaliar a registrabilidade e os riscos de colisão do sinal distintivo **Acomoda UFLA**, realizou-se pesquisa oficial de anterioridade na base de Marcas do **Instituto Nacional da Propriedade Industrial (INPI)** (`https://busca.inpi.gov.br/pePI/`) em **29/11/2026** (entre 10h36 e 10h39, base atualizada até **24/11/2026**).

Em coerência com os CNAEs selecionados na Seção 3.3, a busca contemplou o nome exato, o radical **`ACOMODA`** nas três classes da **Classificação Internacional de Nice (NCL)** aplicáveis ao modelo de negócio e a sigla **`UFLA`** isoladamente:

- **NCL 35:** Publicidade, gestão de negócios, marketing direto e administração de espaços publicitários em portal na internet (alinhada aos CNAEs `6319-4/00`, `7319-0/03` e `7319-0/99`).
- **NCL 36:** Negócios imobiliários (pesquisada preventivamente por afinidade mercadológica e risco de associação pelo consumidor, embora a plataforma não realize corretagem).
- **NCL 42:** Serviços tecnológicos, desenvolvimento e licenciamento de software / SaaS (alinhada ao CNAE `6203-1/00`).

#### Resultados consolidados das buscas no INPI

| Consulta / Termo | Modo & Classe | Total | Processos Encontrados e Situação | Análise de Colisão |
|---|---|---:|---|---|
| **`Acomoda UFLA`** | Exata, todas as classes | **0** | Nenhum processo encontrado na base do INPI. | Inexiste pedido ou registro idêntico para o conjunto completo `"Acomoda UFLA"`. |
| **`ACOMODA`** | Radical, **NCL 35** | **5** | • `922645841` — *GABI MÔNACO MODA E ACESSÓRIOS* (Registro em vigor)<br>• `932064310` — *DARA DRACO MODA MASCULINA* (Aguardando exame de mérito)<br>• `943254019` — *TEMPO ACOMODAÇÕES* (`TEMPO GESTAO IMOBILIARIA LTDA`, Aguardando exame de mérito)<br>• `943743516` — *MARIA ROSA & CO. MODA E ACESSÓRIOS* (Aguardando exame de mérito)<br>• `943862426` — *ESPACO MODA FITNESS* (Aguardando exame de mérito) | 4 resultados referem-se a vestuário/moda (substring `"MODA"`), sem afinidade mercadológica. Apenas `943254019` (*TEMPO ACOMODAÇÕES*) atua no segmento de imóveis/acomodação e está em exame de mérito com radical comum (`ACOMODA`). |
| **`ACOMODA`** | Radical, **NCL 36** | **4** | • `924663316` — *BoraLar ACOMODAÇÕES PARA ENCANTAR* (Pedido definitivamente arquivado)<br>• `925330930` — *VK ACOMODAÇÕES* (Pedido definitivamente arquivado)<br>• `937472123` — *ACOMODA* (`ZULEIDE SOTERO`, Pedido indeferido)<br>• `943232066` — *TEMPO ACOMODAÇÕES* (`TEMPO GESTAO IMOBILIARIA LTDA`, Aguardando exame de mérito) | Pedidos anteriores arquivados ou indeferido (`ACOMODA` isolado foi indeferido). Permanece em exame o pedido `943232066` (*TEMPO ACOMODAÇÕES*), recomendando diferenciação por elemento nominativo forte e apresentação mista. |
| **`ACOMODA`** | Radical, **NCL 42** | **1** | • `944299636` — *MADINGGE Armazenamento que acomoda você.* (`L E SOUSA ARRUDA`, Aguardando exame de mérito) | Ramo distinto (armazenamento/logística; `"acomoda"` aparece em slogan secundário). Baixo risco de colisão em software de moradia estudantil. |
| **`UFLA`** | Exata, todas as classes | **2** | • `818833564` — **`UFLA`** (Nominativa, Classe `41 : 10`, Titular: `UNIVERSIDADE FEDERAL DE LAVRAS`, **Registro de marca em vigor**, prioridade `31/08/1995`)<br>• `827769067` — **`UFLA`** (Mista, `NCL(8) 41`, Titular: `UNIVERSIDADE FEDERAL DE LAVRAS`, Arquivado) | **Impedimento legal direto** para registro por terceiros sem autorização da universidade (ver análise jurídica abaixo). |

#### Evidências visuais das pesquisas no INPI

![Busca exata Acomoda UFLA no INPI](../../evidencias/imagens/pesquisa-inpi/inpi-acomoda-ufla.png)
*Figura 1 (INPI): Pesquisa exata por "Acomoda UFLA" sem filtro de classe (29/11/2026 às 10:36:00) — zero registros encontrados.*

![Busca radical ACOMODA na classe NCL 35](../../evidencias/imagens/pesquisa-inpi/inpi-acomoda-ncl-35.png)
*Figura 2 (INPI): Pesquisa pelo radical "ACOMODA" na classe NCL 35 (29/11/2026 às 10:36:31) — 5 processos encontrados.*

![Busca radical ACOMODA na classe NCL 36](../../evidencias/imagens/pesquisa-inpi/inpi-acomoda-ncl-36.png)
*Figura 3 (INPI): Pesquisa pelo radical "ACOMODA" na classe NCL 36 (29/11/2026 às 10:37:01) — 4 processos encontrados.*

![Busca radical ACOMODA na classe NCL 42](../../evidencias/imagens/pesquisa-inpi/inpi-acomoda-ncl-42.png)
*Figura 4 (INPI): Pesquisa pelo radical "ACOMODA" na classe NCL 42 (29/11/2026 às 10:37:44) — 1 processo encontrado.*

![Busca exata pela sigla UFLA no INPI](../../evidencias/imagens/pesquisa-inpi/inpi-sigla-ufla.png)
*Figura 5 (INPI): Pesquisa exata pela marca "UFLA" (29/11/2026 às 10:39:08) — registro nominativo nº `818833564` em vigor em nome da Universidade Federal de Lavras.*

#### Análise jurídica sobre o uso da sigla "UFLA"

Embora a expressão composta `"Acomoda UFLA"` não possua registro prévio no INPI, a adoção comercial da sigla **"UFLA"** por uma empresa privada enfrenta restrições expressas na **Lei da Propriedade Industrial (Lei nº 9.279/1996 — LPI)**:

1. **Vedação legal a siglas de entidades públicas (art. 124, IV, da LPI):** Não são registráveis como marca *"designação ou sigla de entidade ou órgão público, quando não requerido o registro pela própria entidade ou órgão público"*. Por ser uma autarquia federal de ensino superior, somente a Universidade Federal de Lavras possui legitimidade para requerer o registro de sua sigla oficial, salvo consentimento formal expresso da instituição.
2. **Proteção à marca já registrada e risco de falsa associação (art. 124, XIX e XXIII, da LPI):** Conforme comprovado na Figura 5, a UFLA detém o registro nominativo em vigor nº **`818833564`**. Ainda que a atividade principal da plataforma (classes NCL 35 e 42) difira do ensino superior (classe 41), o uso da sigla `"UFLA"` no nome comercial pode induzir estudantes calouros e famílias a acreditar que o portal é um serviço oficial ou chancelado pela universidade.
3. **Diretriz adotada pelo grupo (mitigação acadêmica vs. operação comercial):**
   - **No escopo acadêmico atual:** mantém-se o nome *Acomoda UFLA* por tratar-se de projeto da disciplina de Empreendedorismo em Sistemas de Informação, acompanhado de aviso expresso nos Termos de Uso (Apêndice C) e na interface de que **não há vínculo administrativo ou chancela oficial da universidade**.
   - **Em eventual operação comercial real:** antes do depósito no INPI ou abertura definitiva na JUCEMG (Seção 3.4), a sociedade deverá optar entre **(a)** solicitar autorização institucional formal junto ao Núcleo de Inovação Tecnológica da universidade (**Nintec/UFLA**), ou **(b)** adotar marca comercial alternativa desvinculada da sigla pública — como ***Acomoda Campus***, ***Acomoda Rep*** ou ***Acomoda Lavras*** — combinada a apresentação mista (nome + logotipo próprio) nas classes **NCL 35** e **NCL 42**, garantindo registrabilidade plena e viabilizando futura expansão para outras cidades universitárias.

#### Fluxo previsto para registro de marca no INPI

Caso a marca definitiva avance para registro, o procedimento eletrônico via portal **e-Marcas** (login Gov.br) segue as etapas: (1) recolhimento da GRU inicial com redução de taxa aplicável a **Microempresa (ME)**; (2) protocolo do pedido por classe (NCL 35 e NCL 42); (3) exame formal e publicação na **Revista da Propriedade Industrial (RPI)**, abrindo prazo de **60 dias** para oposição de terceiros; (4) exame de mérito substantivo; e (5) deferimento, pagamento da taxa de concessão (primeiro decênio) e emissão do certificado, com vigência de **10 anos** prorrogáveis sucessivamente (art. 133 da LPI).

### 4.2. Titularidade e Proteção do Software (Tópico 31 do Relatório)

No ordenamento jurídico brasileiro, programas de computador são protegidos pela **Lei nº 9.609/1998 (Lei do Software)** e, subsidiariamente, pela **Lei nº 9.610/1998 (Lei de Direitos Autorais)**. A proteção nasce automaticamente com a criação do código-fonte e independe de registro prévio, vigorando por **50 anos** contados de 1º de janeiro do ano subsequente à publicação ou criação.

Contudo, para garantir segurança jurídica, prova de anterioridade e facilitar futuras negociações comerciais ou captação de recursos, o plano prevê:
- **Registro de Programa de Computador no INPI:** Realizado de forma eletrônica mediante geração de resumo digital criptográfico (**hash SHA-512**) do código-fonte e preenchimento de Declaração de Veracidade, sem necessidade de expor publicamente o código-fonte. A taxa oficial de referência do INPI para pessoa física ou microempresa é acessível (~R\$ 185,00), com expedição rápida do certificado.
- **Titularidade e Cessão Patrimonial (integração com o Apêndice B):** Atualmente, o software desenvolvido na disciplina encontra-se em **cotitularidade** dos quatro fundadores. Em conformidade com a **Cláusula 5 do Acordo de Fundadores Simulado (Apêndice B)**, todos os direitos patrimoniais sobre código-fonte, interfaces, documentação e bases de dados seriam cedidos de forma total, definitiva e irrevogável à **Acomoda UFLA LTDA** no ato de sua constituição, constando a pessoa jurídica como titular no registro junto ao INPI. Ficam preservados os direitos morais de autoria (inalienáveis) e o direito de citação em portfólio individual.
- **Origem acadêmica:** Conforme registrado na Cláusula 5.5 do Apêndice B, o código foi desenvolvido por iniciativa própria da equipe, em equipamentos pessoais e sem utilização de infraestrutura restrita ou patentes da UFLA; em caso de futura exploração comercial, a política institucional de propriedade intelectual da universidade seria formalmente consultada antes do lançamento.

### 4.3. Licenças e Dependências Tecnológicas (Tópico 32 do Relatório)

O repositório do MVP adota a **Licença MIT** (`LICENSE`), compatível com o caráter acadêmico e aberto da disciplina. Adicionalmente, realizou-se auditoria das dependências diretas declaradas em `frontend/package.json` para verificar compatibilidade com uma eventual operação comercial da empresa:

| Pacote / Biblioteca | Versão (`package.json`) | Finalidade no MVP | Licença | Uso Comercial Permitido? |
|---|---|---|---|---|
| `react` | `^19.3.1` | Biblioteca principal de interface (componentes/estado) | **MIT** | Sim (permissiva) |
| `react-dom` | `^19.3.1` | Renderização da árvore React no navegador | **MIT** | Sim (permissiva) |
| `lucide-react` | `^1.65.0` | Conjunto de ícones vetoriais da interface | **ISC** | Sim (permissiva, equivalente à MIT) |
| `vite` | `^8.3.5` | Bundler e servidor de desenvolvimento | **MIT** | Sim (permissiva) |
| `@vitejs/plugin-react` | `^6.1.2` | Integração oficial React + Vite | **MIT** | Sim (permissiva) |
| `tailwindcss` | `^3.4.19` | Framework utilitário de estilização CSS | **MIT** | Sim (permissiva) |
| `postcss` | `^8.5.32` | Processador de CSS utilizado no build | **MIT** | Sim (permissiva) |
| `autoprefixer` | `^10.6.2` | Prefixos CSS automáticos para compatibilidade entre navegadores | **MIT** | Sim (permissiva) |

**Conclusão da auditoria:** 100% das dependências diretas utilizam licenças **permissivas (MIT e ISC)**, que permitem uso comercial, modificação e distribuição sem exigir a abertura do código-fonte derivado (ausência de risco *copyleft* forte, como GPL), exigindo apenas a manutenção dos avisos de copyright nas distribuições. Em uma futura versão comercial fechada, o repositório privado substituiria a licença pública do código próprio por licença proprietária da empresa.

### 4.4. Inventário de Dados e Análise Inicial de LGPD (Tópico 33 do Relatório)

A adequação do **Acomoda UFLA** à **Lei Geral de Proteção de Dados Pessoais (LGPD — Lei nº 13.709/2018)** foi estruturada desde a concepção da plataforma, distinguindo rigorosamente o comportamento técnico real do MVP em produção no GitHub Pages e o tratamento previsto para a futura operação comercial (com banco de dados PostgreSQL/Supabase e autenticação institucional `@ufla.br`).

#### Inventário de dados: MVP atual vs. versão comercial futura

| Categoria / Fluxo | MVP Atual (Produção Estática) | Versão Comercial Futura (Supabase + Auth `@ufla.br`) | Finalidade | Retenção / Descarte |
|---|---|---|---|---|
| **Visitantes e estudantes buscadores** | **Nenhum dado pessoal coletado.** Não há cadastro, login, formulários de envio ao servidor, cookies de rastreamento ou ferramentas de analytics. | Nome completo, e-mail institucional `@ufla.br`, preferências de busca salvas e lista de favoritos. | Autenticação comunitária (redução de perfis falsos/golpes) e personalização da busca de moradia. | Durante a conta ativa; exclusão ou anonimização mediante solicitação ou inatividade prolongada após vínculo acadêmico. |
| **Preferências locais de interface (`localStorage`)** | Apenas duas chaves técnicas armazenadas no navegador do usuário (`ThemeContext.jsx`): `acomoda_dark_mode` (booleano claro/escuro) e `acomoda_view_mode` (`grid`/`list`). | Mantido localmente ou sincronizado nas preferências da conta autenticada. | Preservar tema visual e modo de exibição escolhidos pelo estudante entre sessões. | Permanece apenas no dispositivo local até limpeza do navegador pelo usuário. |
| **Ofertantes de vagas (repúblicas e proprietários)** | **Apenas dados fictícios/simulados** em `frontend/src/data/vagas_mock.json` (10 imóveis de exemplo, nomes e telefones de WhatsApp ilustrativos). | Nome do responsável, e-mail de contato, número de WhatsApp (`wa.me`), endereço, fotos e despesas detalhadas do imóvel. | Publicação padronizada dos anúncios de moradia, contato direto pelos interessados e moderação de qualidade. | Enquanto o anúncio estiver ativo; remoção imediata ao encerramento da vaga ou solicitação do titular. |
| **Anunciantes B2B hiperlocais** | **Não implementado no MVP** (monetização modelada na Seção 5). | Razão social, CNPJ, nome/e-mail/telefone do representante comercial e dados fiscais para emissão de NFS-e. | Execução do contrato de publicidade local, faturamento (Pix/boleto) e cumprimento de obrigações fiscais em Lavras/MG. | Vigência contratual + prazo legal fiscal/tributário (mínimo de 5 anos para documentos fiscais). |
| **Logs de acesso e segurança** | Não há backend próprio; apenas logs técnicos de infraestrutura HTTP tratados diretamente pela plataforma GitHub Pages sob a política da GitHub/Microsoft. | Registro de endereço IP, data e hora de acesso e eventos de autenticação (Supabase/servidor de aplicação). | Segurança da informação, prevenção a fraudes/abusos e cumprimento do **art. 15 do Marco Civil da Internet** (Lei nº 12.965/2014). | Mínimo legal de **6 meses** para registros de acesso a aplicações de internet, sob sigilo e guarda segura. |
| **Denúncias e moderação** | Canal externo previsto apenas de forma documental na fase acadêmica. | Identificação do denunciante autenticado, ID do anúncio reportado, motivo e evidências enviadas. | Prevenção a anúncios falsos, fraudes de falsa caução e remoção de conteúdo irregular. | Até conclusão da análise e eventual prazo prescricional de defesa/auditoria. |
| **Redirecionamento externo via WhatsApp (`wa.me`)** | Botão monta URL `https://wa.me/{numero}?text=...` (`formatters.js`). Nenhum dado da conversa transita pelo Acomoda UFLA. | Mesmo fluxo *self-service*: o contato ocorre fora dos servidores da plataforma. | Permitir comunicação direta e sem intermediação entre estudante e responsável pelo imóvel. | Não aplicável (tratamento integralmente externo no aplicativo WhatsApp/Meta). |

> **Ausência de coleta de dados pessoais sensíveis (art. 5º, II, da LGPD):** A plataforma **não coleta, armazena ou trata dados sobre origem racial ou étnica, convicção religiosa, opinião política, filiação sindical, dados genéticos, biométricos ou referentes à saúde ou à vida sexual**. O campo `generoMoradia` presente em `vagas_mock.json` (`feminina`, `masculina` ou `mista`) descreve exclusivamente uma característica objetiva da oferta de alojamento compartilhado (como repúblicas femininas ou masculinas), e não um dado pessoal sensível coletado dos visitantes.

#### Bases legais aplicáveis (art. 7º da Lei nº 13.709/2018)

Como o MVP estático não coleta dados pessoais diretamente, a análise de bases legais concentra-se na operação comercial planejada (mantendo coerência com a Política de Privacidade do Apêndice C):

1. **Execução de contrato ou de procedimentos preliminares (art. 7º, V):** base principal para o cadastro de estudantes, publicação de anúncios por ofertantes e contratação de espaços publicitários por comércios B2B locais, pois o tratamento é estritamente necessário para viabilizar o serviço solicitado pelo usuário.
2. **Cumprimento de obrigação legal ou regulatória pelo controlador (art. 7º, II):** aplicável à guarda de registros de acesso por 6 meses (art. 15 da Lei nº 12.965/2014 — Marco Civil da Internet) e à emissão/arquivamento de documentos fiscais e NFS-e perante a Prefeitura de Lavras e a Receita Federal.
3. **Legítimo interesse do controlador (art. 7º, IX):** aplicável à moderação antifraude, segurança da plataforma e métricas agregadas anônimas de desempenho, mediante avaliação prévia de balanceamento (LIA — *Legitimate Interest Assessment*) para assegurar que não haja violação às liberdades e garantias fundamentais dos estudantes.
4. **Consentimento do titular (art. 7º, I):** exigido sempre que houver comunicações promocionais opcionais, envio de alertas de novas vagas por e-mail ou eventual uso futuro de cookies não essenciais, sendo livre, informado, inequívoco e revogável a qualquer momento.

#### Papéis de governança: Controlador, Operadores e Encarregado (DPO)

- **Controlador (art. 5º, VI):** Na simulação empresarial, a **Acomoda UFLA LTDA** atua como controladora, tomando as decisões referentes às finalidades e aos meios de tratamento dos dados pessoais coletados na plataforma.
- **Operadores (art. 5º, VII):**
  - *No MVP atual:* a infraestrutura de hospedagem estática do **GitHub Pages** (GitHub, Inc.) processa requisições HTTP estáticas sem acesso a dados cadastrais de usuários finais.
  - *Na versão comercial futura:* fornecedores de nuvem e banco de dados (ex.: **Supabase / AWS**), serviço de envio de e-mails transacionais e gateway de pagamento/emissão fiscal atuarão como operadores vinculados por **Acordo de Processamento de Dados (DPA)**, observando as salvaguardas de transferência internacional previstas no **art. 33 da LGPD** quando servidores estiverem fora do Brasil.
  - *Controlador independente:* ao clicar em **"Chamar no WhatsApp"**, o usuário é redirecionado para serviço externo da **Meta Platforms (WhatsApp)**, que passa a atuar como controladora independente sob seus próprios termos e política de privacidade.
- **Encarregado pelo Tratamento de Dados Pessoais / DPO (art. 41):** Em conformidade com a **Resolução CD/ANPD nº 2/2022** (que aprova o regulamento de aplicação da LGPD para agentes de tratamento de pequeno porte, incluindo microempresas e startups), há flexibilização quanto à obrigatoriedade de indicação formal de DPO, permanecendo obrigatória a disponibilização de um **canal de comunicação direto com o titular**. Como boa prática de governança, o grupo designa internamente o sócio **Nicolas Matheus Lima Oliveira** (área de Dados, Privacidade e Design/UX, conforme o Apêndice B) como ponto focal simulado de privacidade, por meio do canal `privacidade@acomodaufla.com.br`.

#### Direitos dos titulares, segurança e incidentes (arts. 18, 19, 46 e 48)

- **Direitos garantidos (art. 18):** confirmação da existência de tratamento; acesso aos dados; correção de dados incompletos, inexatos ou desatualizados; anonimização, bloqueio ou eliminação de dados desnecessários ou tratados em desconformidade; portabilidade (quando aplicável); eliminação dos dados tratados com consentimento; informação sobre compartilhamento com terceiros; informação sobre a possibilidade de não fornecer consentimento; e revogação do consentimento.
- **Prazos de resposta (art. 19):** fornecimento de confirmação ou acesso em formato simplificado de forma **imediata**, ou por meio de declaração clara e completa no prazo de até **15 (quinze) dias** contados do requerimento do titular.
- **Segurança e prevenção (art. 46) e incidentes (art. 48 / Resolução CD/ANPD nº 15/2024):** adoção de controle de acesso por menor privilégio, criptografia em trânsito (HTTPS/TLS) e em repouso na fase comercial, registro de incidentes e comunicação à ANPD e aos titulares em prazo razoável caso ocorra incidente de segurança com risco ou dano relevante (observando o prazo em dobro aplicável a agentes de pequeno porte pela regulamentação da ANPD).

---

## 5. Tributação, Comercialização e Estratégia de Mercado

### 5.1. Pesquisa Tributária e Cenários Financeiros (Tópico 34 do Relatório)

#### Enquadramento no Simples Nacional: Anexo III vs. Anexo V e Fator R

Conforme definido na formalização empresarial simulada (Seções 3.1 e 3.3), a **Acomoda UFLA LTDA** enquadra-se como Microempresa (ME) optante pelo **Simples Nacional** (Lei Complementar nº 123/2006), recolhendo IRPJ, CSLL, PIS, Cofins, CPP e ISS em guia única mensal (**DAS**).

A pesquisa tributária sobre os CNAEs selecionados evidencia um ponto crítico de planejamento fiscal para startups de tecnologia e portais:

- **Anexo III (alíquota inicial de $6,0\%$ na 1ª faixa, até R\$ 180.000,00/ano):** Aplicável diretamente a serviços de publicidade e marketing direto (ex.: CNAE `7319-0/03`) e também às atividades de portais na internet (`6319-4/00`) e licenciamento de software (`6203-1/00`) **quando o Fator R for igual ou superior a $28\%$**.
- **Anexo V (alíquota inicial de $15,5\%$ na 1ª faixa, até R\$ 180.000,00/ano):** Aplicável às atividades intelectuais e de tecnologia (`6319-4/00` e `6203-1/00`) **quando o Fator R for inferior a $28\%$**.
- **Regra do Fator R:** Calculado pela razão entre a folha de salários/pró-labore (incluindo encargos como INSS e FGTS) e a receita bruta acumulada nos últimos 12 meses:
  $$\text{Fator R} = \frac{\text{Folha de Salários e Pró-labore (12 meses)}}{\text{Receita Bruta Acumulada (12 meses)}}$$

**Impacto na margem e estratégia tributária:** A diferença entre o Anexo III ($6,0\%$) e o Anexo V ($15,5\%$) representa **$9,5$ pontos percentuais** sobre o faturamento bruto. Na fase inicial sem pró-labore, o faturamento oriundo de ações de marketing direto (`7319-0/03`) tributa diretamente no Anexo III ($6,0\%$), enquanto receitas enquadradas exclusivamente no CNAE de portal (`6319-4/00`) sem folha estariam sujeitas ao Anexo V ($15,5\%$) — caso em que o planejamento via pró-labore mínimo (Cláusula 6ª do Contrato Social) pode ser ativado estrategicamente assim que o faturamento justificar a economia fiscal.

#### Projeção Financeira em 3 Cenários (12 Meses — Ano 1)

A tabela abaixo projeta os primeiros 12 meses de operação comercial considerando o **ticket médio ponderado de R\$ 110,00/mês** (Seção 5.2), custo fixo operacional de **R\$ 350,00/mês** (R\$ 4.200,00/ano, Seção 2.4) e tributação no **Anexo III ($6,0\%$)**, apresentando também a linha de sensibilidade caso toda a receita fosse tributada no **Anexo V ($15,5\%$)**:

| Indicador Financeiro (12 Meses) | Cenário Conservador | Cenário Realista | Cenário Otimista |
|---|---:|---:|---:|
| Média de anunciantes B2B ativos/mês | **5** (2 a 8 ao longo do ano) | **12** (4 a 18 ao longo do ano) | **22** (8 a 32 ao longo do ano) |
| Total de mensalidades faturadas no ano | 60 | 144 | 264 |
| Ticket médio mensal ponderado | R\$ 110,00 | R\$ 110,00 | R\$ 110,00 |
| **Receita Bruta Anual** | **R\$ 6.600,00** | **R\$ 15.840,00** | **R\$ 29.040,00** |
| (-) Impostos Simples Nacional — Anexo III ($6,0\%$) | -R\$ 396,00 | -R\$ 950,40 | -R\$ 1.742,40 |
| (-) Tarifas de cobrança Pix/Boleto (~$1,5\%$) | -R\$ 99,00 | -R\$ 237,60 | -R\$ 435,60 |
| **(=) Receita Líquida de Vendas** | **R\$ 6.105,00** | **R\$ 14.652,00** | **R\$ 26.862,00** |
| (-) Custos Fixos Operacionais ($12 \times \text{R\$ } 350,00$) | -R\$ 4.200,00 | -R\$ 4.200,00 | -R\$ 4.200,00 |
| **(=) Resultado Líquido Operacional (Anexo III — 6%)** | **+R\$ 1.905,00** | **+R\$ 10.452,00** | **+R\$ 22.662,00** |
| Margem Líquida Operacional (Anexo III) | **$28,9\%$** | **$66,0\%$** | **$78,0\%$** |
| *Sensibilidade: Resultado Líquido se Anexo V ($15,5\%$)* | *+R\$ 1.278,00* | *+R\$ 8.947,20* | *+R\$ 19.903,20* |

> **Análise de sustentabilidade:** Mesmo no **Cenário Conservador** (média de apenas 5 anunciantes/mês), a operação gera superávit líquido de **R\$ 1.905,00** no Ano 1, valor suficiente para amortizar integralmente o investimento inicial de abertura (**R\$ 685,00**) e manter caixa positivo sem necessidade de aportes adicionais dos sócios.

---

### 5.2. Precificação e Modelo de Cobrança (Tópico 35 do Relatório)

Em estrita coerência com o **1º Pivô** documentado na Seção 6.4, o modelo de monetização elimina qualquer barreira financeira para estudantes e concentra a geração de receita na venda de visibilidade hiperlocal para estabelecimentos comerciais de Lavras/MG.

#### Estrutura de planos e preços

| Público / Plano | Valor Mensal | Entregáveis e Posicionamento na Plataforma | Perfil-Alvo |
|---|---:|---|---|
| **Estudantes (Buscadores e Repúblicas/Proprietários)** | **R\$ 0,00 (Gratuito)** | Busca ilimitada, filtros cruzados, comparação de custos totais, publicação gratuita de vagas e botão direto para WhatsApp. | Estudantes da UFLA e ofertantes de moradia em Lavras. |
| **Plano Destaque Bairro (B2B)** | **R\$ 79,90/mês** | Card patrocinado discreto na listagem principal de vagas, selo *"Parceiro Local"* e botão de contato direto via WhatsApp ou Instagram. | Padarias, marmitarias, academias, papelarias e lavanderias de bairro. |
| **Plano Parceiro Campus (B2B)** | **R\$ 149,90/mês** | Todos os benefícios do plano anterior + banner contextual dentro da tela de detalhes das vagas de bairros próximos + espaço para **cupom de desconto exclusivo** para estudantes UFLA. | Provedores de internet fibra, empresas de frete/mudança, móveis usados e imobiliárias/seguradoras locais. |
| **Pacote Semestral Volta às Aulas (B2B)** | **R\$ 389,70 / trimestre** *(equiv. R\$ 129,90/mês)* | Cobertura completa do Plano Parceiro Campus durante os 3 meses de pico de ingresso (SISU/PAS e início de semestre), com desconto de ~$13\%$. | Comércios com alta demanda sazonal de instalação de calouros. |

*(Nota metodológica: o ticket médio de **R\$ 110,00/mês** utilizado nas projeções das Seções 2.4 e 5.1 reflete um mix conservador de ~$57\%$ de assinantes no Plano Destaque Bairro e ~$43\%$ no Plano Parceiro Campus.)*

#### Meios de pagamento e cobrança

- **Cobrança recorrente digital:** Emissão mensal via gateway brasileiro de baixo custo (ex.: **Asaas** ou **Mercado Pago**), utilizando **Pix (QR Code / Pix Copia e Cola)** ou **boleto bancário** com envio automático por e-mail e WhatsApp.
- **Ausência de fidelidade abusiva:** Contratos mensais com renovação automática e cancelamento simples mediante aviso prévio de 15 dias, reduzindo a resistência de adesão do pequeno comerciante local.

---

### 5.3. Simulação da Primeira Operação Comercial (Tópico 36 do Relatório)

Para validar a operacionalização comercial e fiscal do negócio, simula-se o fluxo completo da primeira venda B2B para um cliente local fictício representativo de Lavras/MG: **UaiNet Fibra Lavras LTDA** (provedor regional de internet banda larga).

1. **Abordagem e apresentação de valor:** O sócio responsável pela área comercial (Anthony) visita o estabelecimento e apresenta o mídia kit do **Acomoda UFLA**, destacando o mercado de **7.207 estudantes migrantes da UFLA** (com ~1.135 novos calouros por semestre que precisam contratar internet logo na primeira semana de mudança para repúblicas e apartamentos).
2. **Aceite e escolha do plano:** O gestor comercial do provedor opta pelo **Plano Parceiro Campus (R\$ 149,90/mês)**, oferecendo um cupom promocional (`CALOUROUFLA` — isenção de taxa de instalação) exibido na página de detalhes das vagas dos bairros Centro, Aquenta Sol e Jardim Floresta.
3. **Formalização:** Envio e aceite eletrônico de **Termo de Veiculação Publicitária** de 1 página (contendo prazo, arte fornecida pelo anunciante, link de destino e cláusula de conformidade com a LGPD).
4. **Faturamento e recebimento via Pix:** Geração de cobrança no valor de **R\$ 149,90** via gateway; o cliente efetua o pagamento instantâneo via **Pix** para a conta jurídica da **Acomoda UFLA LTDA** (liquidação em D+0, com tarifa estimada de R\$ 1,49).
5. **Emissão simulada de NFS-e e apuração do DAS:**
   - Em conformidade com o **padrão nacional de NFS-e** adotado pela Prefeitura Municipal de Lavras a partir de 01/01/2026 (Seção 3.4), a empresa emite a Nota Fiscal de Serviços Eletrônica discriminando: *"Veiculação de material publicitário digital e divulgação de oferta promocional em portal na internet — Plano Parceiro Campus (competência mensal)"*, vinculada ao CNAE `6319-4/00` / `7319-0/99`, no valor bruto de **R\$ 149,90**.
   - Na apuração mensal pelo **Simples Nacional (Anexo III — alíquota de $6,0\%$)**, o tributo devido sobre esta operação na guia **DAS** é de:
     $$149,90 \times 0,06 = \mathbf{\text{R\$ } 8,99}$$
     resultando em margem líquida direta de **R\$ 139,42** após imposto e tarifa bancária.
6. **Ativação e relatório de entrega:** O banner com o cupom é publicado na plataforma no mesmo dia e, ao final de 30 dias, o anunciante recebe um relatório objetivo contendo o total de visualizações e cliques no botão do cupom/WhatsApp para comprovar o retorno do investimento (ROI) e garantir a renovação.

---

### 5.4. Estratégia Inicial de Entrada no Mercado — Go-to-Market (Tópico 37 do Relatório)

Por tratar-se de uma plataforma multilateral com dois lados interdependentes (estudantes/vagas e anunciantes B2B), a estratégia de *Go-to-Market* (GTM) foi desenhada para concentrar esforços nos **dois picos semestrais do calendário acadêmico da UFLA** (chamadas do SISU/PAS e início das aulas):

#### Frente 1 — Aquisição de Estudantes e Vagas (Oferta e Demanda)

- **Ativação nos grupos de calouros (WhatsApp e Instagram):** Divulgação coordenada nos grupos oficiais e informais de ingressantes de cada curso da UFLA logo após a divulgação das listas de aprovados, posicionando o link do portal como guia gratuito de moradia com custos transparentes.
- **Parcerias estudantis institucionais:** Articulação com o **Diretório Central dos Estudantes (DCE)**, **Centros Acadêmicos (CAs)** e **Atléticas** para compartilhamento nos canais de recepção de calouros (*Trote Solidário* / semanas de acolhimento).
- **Ações físicas de baixo custo no campus:** Fixação de cartazes informativos com **QR Code** nos murais autorizados do Restaurante Universitário (RU), Centro de Convivência e pavilhões de aula, direcionando diretamente para o catálogo filtrado.
- **Captação ativa de repúblicas:** Mapeamento e cadastro assistido das 30 primeiras vagas reais junto a repúblicas tradicionais e grupos de repasse de vagas de Lavras antes do pico de matrícula, garantindo oferta inicial relevante desde o primeiro dia.

#### Frente 2 — Aquisição dos Primeiros Anunciantes B2B Locais

- **Prospecção consultiva presencial (*porta a porta*) + WhatsApp:** Visita direta a **20 comércios estratégicos** localizados nos principais corredores universitários de Lavras (Trevo da UFLA, Centro, Aquenta Sol e Jardim Floresta).
- **Oferta de *Early Adopter* (30 dias gratuitos):** Concessão de **1 mês gratuito** do Plano Destaque Bairro para os 10 primeiros comércios parceiros em troca de autorização de uso da marca como caso inicial, validação de métricas de cliques e depoimento comercial — eliminando o risco percebido pelo lojista antes da primeira cobrança recorrente.

---

### 5.5. Métricas (Tópico 38 do Relatório)

Para acompanhar a tração do produto, o equilíbrio entre oferta e demanda e a saúde financeira do modelo B2B, definem-se os seguintes indicadores-chave de desempenho (**KPIs**):

| Categoria | Métrica (KPI) | Fórmula / Forma de Mensuração | Meta Inicial (Ano 1) |
|---|---|---|---|
| **Produto** | **CTR do Botão WhatsApp** (*Click-Through Rate*) | $\frac{\text{Cliques em "Chamar no WhatsApp"}}{\text{Visualizações únicas de vagas}} \times 100$ | **$\ge 18\%$** |
| **Produto** | **Taxa de Uso de Filtros** | $\frac{\text{Sessões com aplicação de } \ge 1 \text{ filtro}}{\text{Total de sessões no portal}} \times 100$ | **$\ge 55\%$** |
| **Crescimento** | **MAU** (*Monthly Active Users*) | Total de estudantes únicos que acessam a plataforma no mês (pico semestral) | **350 a 500 MAU** nos meses de pico |
| **Crescimento** | **Liquidez de Vagas Ativas** | Número de vagas reais ativas e verificadas disponíveis por semestre | **$\ge 40$ vagas ativas/semestre** |
| **Negócio B2B** | **MRR** (*Monthly Recurring Revenue*) | $\sum (\text{Assinaturas B2B ativas no mês} \times \text{Ticket do plano})$ | **R\$ 1.320,00/mês** (média Cenário Realista) |
| **Negócio B2B** | **CAC** (*Customer Acquisition Cost*) | $\frac{\text{Gastos com vendas e marketing B2B no período}}{\text{Novos anunciantes B2B convertidos}}$ | **$\le \text{R\$ } 60,00$** (prospecção direta dos sócios) |
| **Negócio B2B** | **Churn Mensal B2B** | $\frac{\text{Anunciantes B2B cancelados no mês}}{\text{Total de anunciantes ativos no início do mês}} \times 100$ | **$\le 8\%/\text{mês}$** (retenção média $\ge 12$ meses) |
| **Negócio B2B** | **LTV e Relação LTV/CAC** | $\text{LTV} = \frac{\text{Ticket Médio } \times \text{ Margem Bruta}}{\text{Churn Mensal}}$ | **LTV $\approx$ R\$ 1.270,00** ($\text{LTV/CAC} > 20\times$) |

---

### 5.6. Riscos e Limitações (Tópico 39 do Relatório)

#### Matriz de Riscos do Empreendimento

| Risco Mapeado | Categoria | Probabilidade | Impacto | Estratégia de Prevenção e Mitigação |
|---|---|---|---|---|
| **1. Sazonalidade acadêmica e desintermediação** (queda de acessos entre semestres e contato direto fora da plataforma) | Mercado / Operacional | **Alta** | **Médio** | Concentrar aquisição e pacotes comerciais (trimestrais/semestrais) nos picos SISU/PAS; manter valor contínuo fora do pico por meio de cupons recorrentes de comércios locais e vagas de transferência/intercâmbio. |
| **2. Anúncios falsos, desatualizados ou golpes de "falsa caução"** | Operacional / Jurídico | **Média** | **Alto** | Exigir autenticação futura via e-mail institucional `@ufla.br` para ofertantes estudantis; exibir alerta permanente de segurança na interface contra depósitos antecipados; manter botão de denúncia rápida e expiração automática de anúncios após 30 dias sem confirmação. |
| **3. Problema do "ovo e da galinha" (*cold start* bilateral)** | Mercado | **Média** | **Alto** | Cadastrar manualmente as primeiras 30 vagas antes do lançamento público; oferecer 30 dias gratuitos (*early adopter*) para os primeiros 10 comércios B2B gerarem prova social sem risco. |
| **4. Restrição legal ao uso da sigla "UFLA" no registro de marca** | Jurídico / PI | **Alta** | **Médio** | Conforme diagnosticado na pesquisa real no INPI (Seção 4.1, art. 124, IV, da Lei nº 9.279/1996), solicitar autorização formal via Nintec/UFLA ou migrar a marca comercial para ***Acomoda Campus*** ou ***Acomoda Lavras*** antes de eventual operação empresarial. |
| **5. Enquadramento tributário desfavorável no Anexo V ($15,5\%$)** | Financeiro / Fiscal | **Média** | **Baixo** | Estruturar o faturamento segregando serviços de marketing direto (Anexo III — $6\%$) e monitorar mensalmente o Fator R ($\ge 28\%$) junto à contabilidade assim que a receita comportar pró-labore. |

#### Limitações atuais do MVP

Para manter transparência técnica e acadêmica, registram-se as principais limitações do protótipo funcional atual (`https://ez1309.github.io/empreendedorismo/`), já mapeadas para evolução no roadmap (Tópico 42):

- **Base de anúncios estática (`vagas_mock.json`):** O MVP opera sem banco de dados e sem painel de autoatendimento (*self-service*) para que repúblicas e proprietários publiquem ou editem suas próprias vagas em tempo real.
- **Ausência de autenticação institucional:** Ainda não há login via `@ufla.br` ou verificação automatizada de vínculo dos anunciantes, recurso previsto para a fase comercial em Supabase/PostgreSQL.
- **Módulo visual de anúncios B2B não codificado na interface:** Embora a monetização B2B hiperlocal esteja modelada e precificada nesta entrega, os espaços visuais de banners e cupons de parceiros ainda não foram incorporados ao layout público do MVP.

---

## 6. Governança, Ética, IA e Registro de Contribuições

### 6.1. Privacidade, Segurança, Acessibilidade e Ética (Tópico 40 do Relatório)

#### Segurança da informação e proteção em trânsito (HTTPS)

Mesmo operando como aplicação estática no MVP, o **Acomoda UFLA** incorpora práticas concretas de segurança verificáveis no código-fonte e na publicação:

- **HTTPS/TLS obrigatório:** A aplicação é servida exclusivamente por **HTTPS** no GitHub Pages (`https://ez1309.github.io/empreendedorismo/`). Todas as referências externas no código — fontes tipográficas (`https://fonts.googleapis.com`, `https://fonts.gstatic.com`), imagens ilustrativas (`https://images.unsplash.com`) e links de contato (`https://wa.me/`) — utilizam HTTPS, evitando alertas de conteúdo misto (*mixed content*) e protegendo a integridade do tráfego.
- **Prevenção contra *reverse tabnabbing* e injeção em links:** Os links externos abertos em nova aba (`target="_blank"`) nos componentes `VagaCard.jsx`, `VagaModal.jsx` e `VagaDetalhes.jsx` declaram explicitamente `rel="noopener noreferrer"` (ou `rel="noreferrer"`), impedindo acesso à propriedade `window.opener`. Na montagem da URL do WhatsApp (`frontend/src/utils/formatters.js`), o número passa por sanitização numérica (`replace(/\D/g, '')`) e o texto pré-preenchido é codificado com `encodeURIComponent()`.
- **Proteção contra XSS e ausência de superfície de ataque no MVP:** Por ser uma SPA sem backend dinâmico e renderizada via React 19 (que realiza escape automático em interpolações JSX sem uso de `dangerouslySetInnerHTML`), não há banco de dados exposto nem armazenamento de credenciais no cliente.
- **Controles previstos para a versão comercial:** Na migração para Supabase/PostgreSQL (Tópico 22), serão adotados autenticação institucional com verificação de e-mail `@ufla.br`, políticas de *Row Level Security* (RLS) no PostgreSQL, cabeçalhos HTTP de segurança (`Content-Security-Policy`, `Strict-Transport-Security`, `X-Content-Type-Options`) e limitação de taxa (*rate limiting*) nas rotas de criação de anúncios e denúncias.

#### *Privacy by Design* e *Privacy by Default*

Os princípios do art. 46, § 2º, da LGPD norteiam a experiência desde o desenho inicial:

- **Navegação sem fricção e sem coleta:** O estudante explora o catálogo completo, aplica filtros cruzados e compara imóveis sem criar conta, sem fornecer telefone/e-mail e sem aceitar rastreadores.
- **Zero cookies de rastreamento ou publicidade:** A aplicação não instala cookies analíticos ou de terceiros. O `localStorage` restringe-se estritamente às preferências funcionais `acomoda_dark_mode` e `acomoda_view_mode` (`ThemeContext.jsx`).
- **Contato por iniciativa ativa (*opt-in*):** A interação com o ofertante só ocorre quando o próprio estudante decide clicar em **"Chamar no WhatsApp"**, mantendo seu número oculto na plataforma até essa ação voluntária.

#### Acessibilidade e auditoria de contraste WCAG 2.1 (Light e Dark Mode)

A paleta oficial do MVP (`frontend/src/context/ThemeContext.jsx`) foi concebida para oferecer leitura confortável tanto durante o dia (**Modo Claro — identidade UFLA**) quanto em sessões noturnas (**Modo Escuro — Space Indigo & Verde Pastel Aveludado**, eliminando tons neon fatigantes). Uma verificação matemática das razões de contraste conforme a fórmula de luminância relativa das diretrizes **WCAG 2.1** confirma os seguintes índices reais:

| Modo | Combinação de Cores (Elemento / Fundo) | Hexadecimal | Razão de Contraste | Nível WCAG 2.1 |
|---|---|---|---:|---|
| **Light** | Texto principal sobre fundo da página (`bg`) | `#19261E` em `#FAFAFF` | **15,09:1** | **AAA** ($\ge 7,0:1$) |
| **Light** | Texto principal sobre cards (`cardBg`) | `#19261E` em `#FFFFFF` | **15,70:1** | **AAA** ($\ge 7,0:1$) |
| **Light** | Subtexto sobre cards (`subtext`) | `#4D6154` em `#FFFFFF` | **6,66:1** | **AA** ($\ge 4,5:1$) |
| **Light** | Texto branco sobre Verde UFLA (`heroBg` / `primary`) | `#FFFFFF` em `#006B3E` | **6,62:1** | **AA** ($\ge 4,5:1$) |
| **Light** | Subtexto do banner sobre Verde UFLA (`heroSubtext`) | `#D1EAD9` em `#006B3E` | **5,20:1** | **AA** ($\ge 4,5:1$) |
| **Light** | Texto de badge secundário (`secondaryText` / `secondaryBg`) | `#006B3E` em `#E8F5E9` | **5,88:1** | **AA** ($\ge 4,5:1$) |
| **Light** | Texto de destaque (`accentText` / `accentBg`) | `#3B5905` em `#F1F8E3` | **7,37:1** | **AAA** ($\ge 7,0:1$) |
| **Dark** | Texto principal sobre fundo noturno (`bg`) | `#FAFAFF` em `#171825` | **16,91:1** | **AAA** ($\ge 7,0:1$) |
| **Dark** | Texto principal sobre cards (`cardBg`) | `#FAFAFF` em `#23253A` | **14,45:1** | **AAA** ($\ge 7,0:1$) |
| **Dark** | Subtexto sobre cards (`subtext`) | `#9AA0B8` em `#23253A` | **5,79:1** | **AA** ($\ge 4,5:1$) |
| **Dark** | Subtexto do banner sobre Space Indigo (`heroSubtext`) | `#A7B6C8` em `#1F2136` | **7,65:1** | **AAA** ($\ge 7,0:1$) |
| **Dark** | Texto escuro sobre botão primário (`primaryText` / `primary`) | `#151722` em `#78C295` | **8,45:1** | **AAA** ($\ge 7,0:1$) |
| **Dark** | Texto de badge escuro (`secondaryText` / `secondaryBg`) | `#A3D9B5` em `#22322A` | **8,44:1** | **AAA** ($\ge 7,0:1$) |
| **Dark** | Texto branco sobre botão WhatsApp (`whatsappText` / `whatsappBtn`) | `#FFFFFF` em `#4A9C6D` | **3,35:1** | **AA Large** ($\ge 3,0:1$; ponto de melhoria) |

**Boas práticas já implementadas e melhorias mapeadas:**
- **Já implementado:** Atributos `alt` descritivos nas imagens dos imóveis (`VagaCard.jsx`, `VagaModal.jsx`, `VagaDetalhes.jsx`), `aria-label="Alternar tema claro e escuro"` no botão de alternância de tema (`Header.jsx`), suporte a tipografia legível (`Inter`) e layout responsivo para dispositivos móveis.
- **Melhorias mapeadas para a próxima iteração:** Ajuste do botão de WhatsApp no Dark Mode (escurecendo o fundo para `#2E7D52` ou adotando texto `#151722` sobre `#4A9C6D`, elevando o contraste de **3,35:1** para acima de **4,5:1** em texto normal), implementação de *focus trap* e fechamento via tecla `Esc` no `VagaModal.jsx`, regiões `aria-live` para anunciar dinamicamente a contagem de vagas filtradas a leitores de tela e adição de *skip link* ("Ir para o conteúdo principal").

#### Ética nas pesquisas acadêmicas e integridade do projeto

Toda a investigação empírica conduzida nas Entregas 1, 2 e 4 seguiu compromissos éticos explícitos:

- **Consentimento livre e anonimato:** Os questionários via Google Forms (13 participantes na validação do problema — Entrega 2; e testes dirigidos do MVP — Entrega 4) informaram previamente a finalidade estritamente acadêmica da pesquisa, com participação voluntária e divulgação exclusivamente anônima e agregada, sem exposição pública de dados de contato dos respondentes.
- **Proteção de terceiros no protótipo:** Os 10 anúncios em `frontend/src/data/vagas_mock.json` usam nomes, telefones e endereços ilustrativos/simulados, evitando expor dados pessoais ou imóveis reais de moradores de Lavras sem autorização.
- **Transparência institucional e integridade científica:** O projeto declara de forma clara não possuir vínculo oficial ou chancela da administração da Universidade Federal de Lavras (UFLA) e, conforme detalhado na Seção 6.2, nenhuma entrevista, resposta ou evidência empírica foi fabricada por Inteligência Artificial.

### 6.2. Uso de Inteligência Artificial (Tópico 41 do Relatório)

Em conformidade com a Seção 23 da especificação da disciplina, a equipe declara de forma transparente o uso de ferramentas de Inteligência Artificial generativa como apoio técnico e redacional ao longo do projeto:

| Critério | Detalhamento |
|---|---|
| **Ferramentas utilizadas** | Agentes de programação e assistentes baseados em LLMs (**Antigravity** e **Codex**). |
| **Finalidade** | Acelerar a geração e refatoração de código frontend, apoiar a prototipação de layouts/temas, revisar a clareza e coerência da documentação e organizar a estruturação dos relatórios. |
| **Atividades apoiadas** | Estruturação inicial do projeto Vite/React/Tailwind, criação de componentes visuais e ajustes de responsividade/contraste, geração de exemplos de dados mockados realistas de Lavras (`vagas_mock.json`), revisão ortográfica e estruturação de minutas simuladas. |
| **Forma de revisão humana** | Todo código gerado foi revisado, testado localmente (`npm run dev` / `npm run build`), integrado via Pull Requests revisados no GitHub e validado no ambiente publicado do GitHub Pages. Todos os textos, citações legais, números de pesquisa e decisões de negócio foram verificados e ajustados manualmente pelos integrantes. |
| **Limitações percebidas** | Tendência a sugerir soluções superdimensionadas para o escopo de um MVP, eventuais imprecisões em detalhes jurídicos ou locais (ex.: legislação atualizada ou particularidades de Lavras/MG) e necessidade constante de validação humana para manter coerência entre as entregas. |

> **Declaração de integridade das evidências:** Ferramentas de IA **não foram utilizadas** para fabricar entrevistas, participantes, respostas de questionários, depoimentos ou resultados de testes. Todas as evidências empíricas e referências bibliográficas utilizadas no trabalho são provenientes de fontes verificáveis e interações reais.

### 6.3. Registro das Contribuições dos Integrantes

A rastreabilidade das entregas foi mantida via histórico de commits, branches e Pull Requests no GitHub (além do uso inicial do GitHub Projects nas primeiras etapas). A tabela abaixo consolida a participação efetiva de cada integrante ao longo de todo o semestre:

| Integrante | Entrega 1 (Problema) | Entrega 2 (Validação) | Entrega 3 (Modelo & MVP) | Entrega 4 (MVP & Testes) | Entrega 5 (Consolidação) |
|---|---|---|---|---|---|
| **Ezequiel Dominguez Santos** (`@Ez1309`) | Estrutura inicial do repositório, evidências secundárias (`evidencias.md`), soluções atuais e plano da Etapa 2 (`c0a2f1c`, `568c9ff`, `58d1802`). | Estruturação do documento, validação das hipóteses, revisão do problema/personas e ajustes finais (`d933ed6`, `9be0083`, `f8bf6ec`). | Funcionalidades/MoSCoW, escopo do MVP, planejamento técnico e diagramas SVG do BMC/PBMC (`b868bc7`, `b011814`). | Infraestrutura frontend React/Vite/Tailwind, `vagas_mock.json`, layout base Light/Dark, CI/CD GitHub Actions, PRs #14–#17 e tópicos 1, 2.1 e 2.2 (`01d821a`–`005fa1b`, `2b9377c`). | Pente-fino (`README.md`, links de evidências, `entrega4.md`), Viabilidade Técnica/Operacional, PI de Software, Licenças, Uso de IA, Contribuições e consolidação do Relatório Final em LaTeX/PDF (`e0e3f04`, `0830cb7`, `df00543`). |
| **Lucas Emanuel Neves de Sousa** (`@lucasensousa`) | Identificação do grupo e consolidação dos tópicos 1 a 4 (`ab6b462`). | Visão geral, metodologia, perfil dos participantes e organização das evidências (`174c323`, `b5d02fc`). | Proposta de valor e visão do produto de software (`3ad4825`). | Motor de busca: filtros cruzados avançados e ordenação dinâmica (`useVagas.js`, `SearchSidebar.jsx`, PR #14) + documentação do mecanismo de busca (`22ecd95`, `01f2386`). | Dossiê de Formalização Empresarial Simulada (LTDA, quadro societário, CNAEs, fluxo de abertura em Lavras/MG), Contrato Social (Apêndice A) e Acordo de Fundadores (Apêndice B) (`45cd448`). |
| **Nicolas Matheus Lima Oliveira** (`@nicolas-mtheus`) | Aprimoramento da descrição e contexto do problema (`47e246b`). | Análise de descobertas, comportamento atual e padrões da pesquisa (`6321fd6`). | Modelagem aprofundada dos 9 blocos do BMC e do PBMC (`828887c`). | UI/UX do MVP: contraste da tabela de custos, blocos de valor, `VagaCard`/`VagaModal`/`VagaDetalhes` + tópicos 2.3, 2.4 (screenshots oficiais) e 5 (`c1672c1`, `6115dee`). | Pesquisa de Marca no INPI (5 prints), Inventário de Dados e LGPD, Privacidade/Acessibilidade/Ética (auditoria WCAG), Política de Privacidade/Termos (Apêndice C) e Slides do Pitch (`52d58c5`). |
| **Anthony Jose da Silva** (`@AnthonyJSilva03`) | Formulação e revisão das hipóteses iniciais (`a135f6c`). | Análise dos 5 concorrentes e justificativa da decisão do grupo (`f85f314`). | Wireframes iniciais (`wireframe-inicial.jpg`) e plano de desenvolvimento/validação (`79a5efb`, `9519790`). | Consolidação da metodologia de validação do MVP, resultados dos testes e decisões pós-validação (`5d34b1d`). | Viabilidade Mercadológica (TAM/SAM/SOM) e Financeira, Simples Nacional/Cenários, Precificação B2B, 1ª Operação Comercial, Go-to-Market, Métricas e Riscos (`889a7e7`). |

### 6.4. Registro Formal dos Pivôs do Projeto (Seção 10 da Especificação)

| Etapa do Pivô | 1º Pivô — Modelo de Receita (Entrega 2 $\to$ 3) | 2º Pivô — Arquitetura Técnica do MVP (Entrega 3 $\to$ 4) |
|---|---|---|
| **1. Hipótese original** | Estudantes que ofertam vagas/repasse pagariam uma pequena taxa (R\$ 5–10) para destacar anúncios e reduzir vacância. | O MVP seria construído com backend em Java/Spring Boot + PostgreSQL (Render/Supabase) consumido via Axios pelo React. |
| **2. Evidências coletadas** | Questionário da Entrega 2 (13 respostas): apenas ~31% ofertaram vagas e metade preencheu o quarto em menos de 1 semana gratuitamente via WhatsApp/indicações. | Cronograma curto até a Entrega 4 (2 semanas), escopo MoSCoW já prevendo dados mockados e risco de *cold start* em servidores gratuitos. |
| **3. Resultado observado** | Hipótese de cobrança estudante-para-estudante mostrou-se inconclusiva nesta amostra. | Construir backend e banco em nuvem apenas para servir dados estáticos consumiria tempo sem agregar valor ao teste da hipótese central. |
| **4. Aprendizado** | Cobrar estudantes criaria atrito na adoção inicial e prejudicaria o efeito de rede em um mercado local. | Para validar transparência financeira e *fit* cultural, um frontend rápido com dados estruturados em JSON entrega exatamente a mesma experiência ao testador. |
| **5. Decisão tomada** | Pivotar o modelo de receita para **100% gratuito para estudantes**, sustentado por **publicidade B2B hiperlocal** de comércios do entorno da UFLA. | Pivotar a arquitetura do MVP para **SPA estática em React + Vite + Tailwind + `vagas_mock.json`** publicada no **GitHub Pages** via CI/CD. |
| **6. Alteração realizada** | Reestruturação completa dos blocos de Segmentos de Clientes e Fontes de Receita no BMC (Entrega 3) e precificação B2B na Entrega 5. | Eliminação do backend na Entrega 4, criação do contrato `vagas_mock.json` (10 imóveis de Lavras) e deploy automatizado com custo zero. |

---

## 7. Apêndices

### Apêndice A — Contrato Social Acadêmico Simulado

> ⚠️ **DOCUMENTO ACADÊMICO SIMULADO — SEM VALOR JURÍDICO.** Dados pessoais fictícios. Não protocolado em nenhum órgão.

**CONTRATO SOCIAL DA ACOMODA UFLA LTDA**

Pelo presente instrumento particular, os abaixo qualificados:

1. **EZEQUIEL DOMINGUEZ SANTOS**, brasileiro, solteiro, estudante de Sistemas de Informação e desenvolvedor de software, portador do RG nº 00.000.000 SSP/MG e do CPF nº 000.000.000-00, residente e domiciliado em Lavras/MG, na Rua Fictícia A, nº 101, Centro, CEP 37200-000;
2. **LUCAS EMANUEL NEVES DE SOUSA**, brasileiro, solteiro, estudante de Sistemas de Informação e desenvolvedor de software, portador do RG nº 11.111.111 SSP/MG e do CPF nº 111.111.111-11, residente e domiciliado em Lavras/MG, na Rua Fictícia B, nº 202, Centro, CEP 37200-000;
3. **NICOLAS MATHEUS LIMA OLIVEIRA**, brasileiro, solteiro, estudante de Sistemas de Informação e designer de produto, portador do RG nº 22.222.222 SSP/MG e do CPF nº 222.222.222-22, residente e domiciliado em Lavras/MG, na Rua Fictícia C, nº 303, Centro, CEP 37200-000;
4. **ANTHONY JOSE DA SILVA**, brasileiro, solteiro, estudante de Sistemas de Informação e analista de negócios, portador do RG nº 33.333.333 SSP/MG e do CPF nº 333.333.333-33, residente e domiciliado em Lavras/MG, na Rua Fictícia D, nº 404, Centro, CEP 37200-000;

resolvem constituir uma **Sociedade Empresária Limitada**, regida pelos arts. 1.052 a 1.087 do Código Civil (Lei nº 10.406/2002) e pelas cláusulas seguintes:

**CLÁUSULA 1ª — DENOMINAÇÃO E SEDE**
1.1. A sociedade gira sob o nome empresarial **ACOMODA UFLA LTDA**.
1.2. A sede é em Lavras, Estado de Minas Gerais, na Rua Exemplo, nº 100, Centro, CEP 37200-000.
1.3. A sociedade poderá abrir filiais ou outros estabelecimentos em qualquer localidade, por deliberação dos sócios.

**CLÁUSULA 2ª — OBJETO SOCIAL**
2.1. A sociedade tem por objeto: (a) a operação de portal e plataforma digital de divulgação de anúncios de moradia estudantil e de conteúdo de informação na internet, sem intermediação, corretagem ou participação em contratos de locação; (b) o desenvolvimento e o licenciamento de programas de computador não customizáveis; (c) a prestação de serviços de marketing direto; e (d) a comercialização de espaços publicitários em meio digital e outras atividades de publicidade não especificadas anteriormente.
2.2. As atividades correspondem aos seguintes códigos CNAE: **6319-4/00** (principal); **6203-1/00**, **7319-0/03** e **7319-0/99** (secundárias).

**CLÁUSULA 3ª — INÍCIO E PRAZO**
3.1. A sociedade inicia suas atividades na data do arquivamento deste contrato na Junta Comercial e tem prazo de duração indeterminado.

**CLÁUSULA 4ª — CAPITAL SOCIAL E QUOTAS**
4.1. O capital social é de **R\$ 4.000,00 (quatro mil reais)**, dividido em **4.000 (quatro mil) quotas** no valor nominal de R\$ 1,00 (um real) cada, totalmente subscrito e integralizado neste ato, em moeda corrente nacional, assim distribuído:

| Sócio | Quotas | Valor (R\$) | Participação |
|---|---:|---:|---:|
| Ezequiel Dominguez Santos | 1.000 | 1.000,00 | 25% |
| Lucas Emanuel Neves de Sousa | 1.000 | 1.000,00 | 25% |
| Nicolas Matheus Lima Oliveira | 1.000 | 1.000,00 | 25% |
| Anthony Jose da Silva | 1.000 | 1.000,00 | 25% |
| **Total** | **4.000** | **4.000,00** | **100%** |

4.2. Cada quota é indivisível em relação à sociedade e dá direito a um voto nas deliberações sociais.
4.3. A responsabilidade de cada sócio é restrita ao valor de suas quotas, mas todos respondem solidariamente pela integralização do capital social (art. 1.052 do Código Civil).
4.4. O capital não poderá ser integralizado com prestação de serviços (art. 1.055, § 2º, do Código Civil).

**CLÁUSULA 5ª — ADMINISTRAÇÃO**
5.1. A administração da sociedade cabe aos quatro sócios, que ficam designados **administradores**, cada qual com atribuição na respectiva área de atuação, conforme o Acordo de Fundadores.
5.2. Cada administrador pode praticar isoladamente os atos de gestão ordinária dentro de sua área. A prática dos atos abaixo exige a assinatura **conjunta de dois administradores**: (a) contratos de valor superior ao limite fixado em ata de reunião de sócios; (b) alienação ou oneração de bens do ativo permanente e da propriedade intelectual; (c) contratação e demissão de empregados; (d) prestação de garantias; e (e) movimentação bancária acima do limite fixado em ata.
5.3. É **vedado** aos administradores usar a denominação social em negócios estranhos ao objeto social, em fiança, aval ou favor de terceiros.
5.4. O sócio **Lucas Emanuel Neves de Sousa** representa a sociedade perante a Junta Comercial, a Receita Federal e a Prefeitura nos atos de registro e cadastro.
5.5. Os administradores declaram, sob as penas da lei, que não estão impedidos de exercer a administração por condenação criminal ou por outra causa legal (art. 1.011, § 1º, do Código Civil).

**CLÁUSULA 6ª — PRÓ-LABORE**
6.1. Os administradores poderão receber pró-labore mensal, fixado em reunião de sócios, observada a capacidade de caixa da sociedade e a legislação previdenciária e tributária.
6.2. Enquanto não houver deliberação em contrário, **não será paga remuneração** aos administradores.

**CLÁUSULA 7ª — EXERCÍCIO SOCIAL E LUCROS**
7.1. O exercício social termina em 31 de dezembro de cada ano, quando serão levantados o balanço patrimonial e o resultado econômico.
7.2. Os lucros apurados serão distribuídos entre os sócios na **proporção de suas quotas**, depois de constituídas as reservas deliberadas pelos sócios.
7.3. Os sócios respondem pelas perdas apuradas, na proporção de suas quotas, até o limite do capital social.

**CLÁUSULA 8ª — DELIBERAÇÕES**
8.1. As deliberações dos sócios são tomadas em reunião ou por assinatura eletrônica em ata, com a aprovação de **mais da metade do capital social**, ou seja, **ao menos três sócios**.
8.2. A modificação deste contrato, a incorporação, fusão ou dissolução e a nomeação ou destituição de administradores exigem aprovação de **mais da metade do capital social** (art. 1.076 do Código Civil, com redação dada pela Lei nº 14.451/2022), o que, com quatro sócios de 25%, corresponde a **ao menos três sócios (75%)**.
8.3. Persistindo **empate** em qualquer deliberação, aplica-se o procedimento de resolução de impasses do Acordo de Fundadores.

**CLÁUSULA 9ª — CESSÃO DE QUOTAS E DIREITO DE PREFERÊNCIA**
9.1. Nenhum sócio poderá ceder, onerar ou transferir suas quotas a terceiros sem a **anuência dos demais sócios**, por escrito, o que afasta a regra supletiva do art. 1.057 do Código Civil.
9.2. Os demais sócios têm **direito de preferência**, na proporção de suas quotas, em igualdade de condições, a ser exercido em até 30 (trinta) dias da comunicação da proposta.
9.3. As quotas estão sujeitas às regras de vesting, direito de compra e saída previstas no Acordo de Fundadores, que os sócios se obrigam a cumprir.

**CLÁUSULA 10ª — RETIRADA, EXCLUSÃO, FALECIMENTO E APURAÇÃO DE HAVERES**
10.1. O sócio que desejar se retirar deverá notificar os demais com antecedência mínima de **60 (sessenta) dias**.
10.2. Pode ser **excluído** o sócio que, por falta grave, ponha em risco a continuidade da empresa (justa causa), por deliberação de sócios que representem mais da metade do capital, após ciência e prazo de 10 (dez) dias para defesa (art. 1.085 do Código Civil).
10.3. Em caso de falecimento, a sociedade continuará com os sócios remanescentes, e os herdeiros receberão o valor das quotas, apurado nos termos da cláusula 10.4, salvo acordo diverso.
10.4. Nas hipóteses desta cláusula, os haveres serão apurados com base em **balanço de determinação** levantado na data do evento e pagos em até **12 (doze) parcelas mensais**, iguais e sucessivas, sem prejuízo das regras específicas de *good leaver* e *bad leaver* do Acordo de Fundadores.

**CLÁUSULA 11ª — ENQUADRAMENTO**
11.1. Os sócios declaram que a sociedade se enquadra como **Microempresa (ME)** nos termos da Lei Complementar nº 123/2006, e que não estão incursos em nenhuma vedação à opção pelo **Simples Nacional**.

**CLÁUSULA 12ª — DECLARAÇÃO DE DESIMPEDIMENTO**
12.1. Os sócios declaram, sob as penas da lei, que não estão impedidos de exercer atividade empresária, nem condenados por crime que vede o acesso à atividade mercantil.

**CLÁUSULA 13ª — FORO**
13.1. Fica eleito o foro da **Comarca de Lavras/MG** para dirimir quaisquer controvérsias oriundas deste contrato, com renúncia a qualquer outro, por mais privilegiado que seja.

E, por estarem justos e contratados, assinam este instrumento, de forma digital, em uma via, na presença de duas testemunhas.

Lavras/MG, 01 de dezembro de 2026.

| Sócio | Assinatura |
|---|---|
| Ezequiel Dominguez Santos (CPF 000.000.000-00) | _______________________ |
| Lucas Emanuel Neves de Sousa (CPF 111.111.111-11) | _______________________ |
| Nicolas Matheus Lima Oliveira (CPF 222.222.222-22) | _______________________ |
| Anthony Jose da Silva (CPF 333.333.333-33) | _______________________ |

Testemunhas: 1) ______________________ (CPF 444.444.444-44) 2) ______________________ (CPF 555.555.555-55)

---

### Apêndice B — Acordo de Fundadores Simulado

> ⚠️ **DOCUMENTO ACADÊMICO SIMULADO — SEM VALOR JURÍDICO.**

**ACORDO DE FUNDADORES DA ACOMODA UFLA LTDA**

**Partes:** Ezequiel Dominguez Santos, Lucas Emanuel Neves de Sousa, Nicolas Matheus Lima Oliveira e Anthony Jose da Silva (os "**Fundadores**"), titulares de 25% das quotas cada, e a **Acomoda UFLA LTDA** (a "**Sociedade**"), como interveniente anuente.

**Considerandos:** (i) os Fundadores desenvolveram em conjunto, durante a disciplina de Empreendedorismo em Sistemas de Informação (UFLA, 2026/2), o projeto Acomoda UFLA; (ii) desejam constituir a Sociedade e regular suas relações; e (iii) pretendem evitar conflitos típicos de startups, como a saída antecipada de um sócio levando consigo parte relevante da empresa.

**CLÁUSULA 1 — PAPÉIS E DEDICAÇÃO**

1.1. Cada Fundador assume as responsabilidades abaixo, sem prejuízo de colaboração entre áreas:

| Fundador | Papel | Responsabilidades principais |
|---|---|---|
| Ezequiel | Tecnologia e Produto | Arquitetura, desenvolvimento, infraestrutura, propriedade intelectual do software, licenças |
| Lucas | Jurídico-societário e Operações | Formalização, contratos, relacionamento com órgãos públicos, rotinas operacionais |
| Nicolas | Dados, Privacidade e Design/UX | LGPD, marca, ética, identidade visual, experiência do usuário, material de divulgação |
| Anthony | Comercial e Financeiro | Prospecção de anunciantes, precificação, caixa, tributos, métricas |

1.2. **Dedicação mínima:** cada Fundador se compromete com **8 (oito) horas semanais**, podendo ser requisitado a até **16 (dezesseis) horas semanais** nos períodos de pico (início de semestre e SISU), respeitada a grade acadêmica.
1.3. Os Fundadores se reunirão ao menos **a cada 15 dias** para acompanhar metas e pendências.
1.4. O descumprimento reiterado da dedicação, após notificação e prazo de 30 dias para regularização, é causa de saída como *bad leaver* (cláusula 4.4).

**CLÁUSULA 2 — VESTING E CLIFF**

2.1. As quotas de cada Fundador ficam sujeitas a **vesting reverso**: são subscritas e integralizadas desde o início, mas **só se consolidam definitivamente** de forma gradual, conforme o tempo de permanência e contribuição.
2.2. **Prazo de vesting: 36 (trinta e seis) meses**, contados da data de constituição da Sociedade (a "**Data-Base**").
2.3. **Cliff de 6 (seis) meses:** antes de completar 6 meses a partir da Data-Base, nenhuma quota se consolida. Ao completar o cliff, consolidam-se **$6/36$ ($16,67\%$)** das quotas do Fundador. Após isso, consolida-se **$1/36$ por mês**, até a totalidade.
2.4. As quotas ainda não consolidadas (as "**Quotas Não Consolidadas**") ficam sujeitas à **opção de compra** da cláusula 4, e o Fundador mantém os direitos políticos e econômicos sobre elas enquanto permanecer na Sociedade.
2.5. **Aceleração:** em caso de venda da Sociedade ou de seu controle a terceiro, ou de dissolução do projeto por decisão unânime, as quotas remanescentes se consolidam integralmente.
2.6. **Licença acadêmica:** o afastamento por intercâmbio, estágio obrigatório ou licença de saúde, devidamente comunicado e de até 6 meses, **não** interrompe o vesting. O que exceder será deliberado pelos demais Fundadores.

| Tempo desde a Data-Base | Quotas consolidadas (de 1.000 por Fundador) |
|---|---:|
| Antes de 6 meses | 0 |
| 6 meses (cliff) | 167 ($16,67\%$) |
| 12 meses | 333 ($33,33\%$) |
| 24 meses | 667 ($66,67\%$) |
| 36 meses | 1.000 ($100\%$) |

**CLÁUSULA 3 — SAÍDA DO FUNDADOR: *GOOD LEAVER* E *BAD LEAVER***

3.1. É ***good leaver*** o Fundador que deixa a Sociedade por: (a) morte ou invalidez permanente; (b) problema de saúde grave e comprovado; (c) conclusão de curso, mudança de cidade ou outro motivo acadêmico ou profissional legítimo, **sem** violar esta cláusula e com aviso prévio de 60 dias; (d) exclusão sem justa causa; ou (e) acordo mútuo com os demais.
3.2. É ***bad leaver*** o Fundador que: (a) descumpre reiteradamente as obrigações de dedicação (cláusula 1.4); (b) comete fraude, desvio de recursos ou abuso de confiança; (c) viola a confidencialidade, a cessão de PI ou a não concorrência; (d) é excluído com justa causa (art. 1.085 do Código Civil); ou (e) abandona o projeto sem aviso prévio de 60 dias.

**CLÁUSULA 4 — OPÇÃO DE COMPRA E PREÇO NA SAÍDA**

4.1. Na saída de um Fundador, a Sociedade ou os demais Fundadores (na proporção de suas quotas) poderão exercer **opção de compra**, em até 60 dias da data da saída.

| Hipótese | Quotas Não Consolidadas | Quotas já consolidadas |
|---|---|---|
| ***Good leaver*** | Compra pelo **valor nominal** (R\$ 1,00 por quota) | O Fundador **mantém** as quotas consolidadas ou as vende pelo **valor justo**, a seu critério e respeitada a preferência dos demais |
| ***Bad leaver*** | Compra pelo **valor nominal** | Compra com **deságio de 50%** sobre o valor justo |

4.2. **Valor justo:** apurado por balanço de determinação ou, se discutido, por avaliador independente escolhido de comum acordo, cujos custos serão divididos entre as partes.
4.3. **Pagamento:** em até **12 parcelas mensais**, iguais e sucessivas, a partir de 30 dias após a transferência das quotas.
4.4. Exercida a opção, o Fundador que sai **renuncia ao cargo de administrador** e assina a alteração contratual em até 10 dias.

**CLÁUSULA 5 — CESSÃO DE PROPRIEDADE INTELECTUAL**

5.1. Todo o **código-fonte, design, interfaces, marcas, bases de dados, documentação e demais obras** criados pelos Fundadores para o Acomoda UFLA, antes ou depois da constituição da Sociedade, são **cedidos de forma total, irrevogável, irretratável e gratuita à Sociedade**, em caráter definitivo, para todo o território nacional e pelo prazo de proteção legal.
5.2. Os Fundadores, atualmente em **cotitularidade** sobre o software desenvolvido na disciplina, **cedem à Sociedade, em conjunto**, os direitos patrimoniais correspondentes, nos termos da Lei nº 9.609/1998 e da Lei nº 9.610/1998. A cessão dos direitos patrimoniais se formaliza por escrito, e o **Registro de Programa de Computador no INPI** (Tópico 31) deve indicar a Sociedade como titular.
5.3. Ficam resguardados os **direitos morais** de autoria, que são inalienáveis, e o direito de cada Fundador de citar o projeto em seu portfólio, com a indicação de autoria.
5.4. Ferramentas e bibliotecas de código aberto utilizadas continuam regidas por suas próprias licenças (Tópico 32).
5.5. **Declaração UFLA:** os Fundadores declaram que o software foi desenvolvido por iniciativa própria, em atividade acadêmica, sem uso de recursos protegidos ou de infraestrutura restrita da UFLA. Se isso for questionado, as partes verificarão a política de propriedade intelectual da instituição antes de qualquer comercialização.

**CLÁUSULA 6 — CONFIDENCIALIDADE E NÃO CONCORRÊNCIA**

6.1. Os Fundadores manterão sigilo sobre informações não públicas da Sociedade (estratégia, dados de anunciantes e usuários, código não publicado, finanças) durante a vigência deste acordo e por **5 (cinco) anos** após a saída. Dados pessoais seguem a LGPD (Tópico 33).
6.2. Não se consideram confidenciais as informações já públicas (ex.: o repositório aberto do MVP) ou exigidas por ordem judicial ou autoridade.
6.3. **Não concorrência e não aliciamento:** por **12 (doze) meses** após a saída, o ex-Fundador não poderá, em Lavras/MG, explorar plataforma concorrente de anúncios de moradia estudantil, nem aliciar anunciantes ou colaboradores da Sociedade.

**CLÁUSULA 7 — RESOLUÇÃO DE IMPASSES (*DEADLOCK*)**

7.1. Com quatro sócios de 25% cada, pode ocorrer empate de $2 \times 2$ em decisões relevantes. Nesse caso, seguem-se, em ordem:
   a) **Reunião de conciliação** entre os Fundadores, em até 7 dias;
   b) persistindo o empate, **mediação** com mediador independente (Lei nº 13.140/2015), em até 30 dias;
   c) persistindo, se a decisão for essencial à continuidade da empresa, qualquer lado poderá oferecer a compra das quotas do outro (**cláusula de compra e venda forçada**): o lado ofertante indica um preço por quota, e o outro lado decide, em 15 dias, se **compra ou vende** ao mesmo preço;
   d) se nenhuma solução for alcançada, os Fundadores podem deliberar a **dissolução** da Sociedade.
7.2. Enquanto durar o impasse, a administração se limita a atos ordinários, preservando o caixa e o serviço ao usuário.

**CLÁUSULA 8 — NOVOS SÓCIOS E EVENTOS DE LIQUIDEZ**

8.1. **Preferência:** em venda de quotas, os demais Fundadores têm preferência proporcional.
8.2. **Tag-along:** se Fundadores que detenham mais de 50% do capital venderem suas quotas a terceiro, os demais podem vender nas mesmas condições.
8.3. **Drag-along:** se Fundadores que detenham **75%** do capital aprovarem a venda total da Sociedade, os demais devem vender nas mesmas condições.
8.4. A entrada de **novos sócios** (inclusive investidores ou colaboradores com opção de quotas) depende de aprovação de três quartos do capital e da adesão ao presente acordo.

**CLÁUSULA 9 — VIGÊNCIA E HIERARQUIA**

9.1. Este acordo vigora enquanto os Fundadores forem sócios e se aplica às suas relações internas. Em caso de conflito com o Contrato Social **perante terceiros**, prevalece o Contrato Social, e os Fundadores devem alterá-lo para refletir este acordo.
9.2. Alterações exigem a assinatura de todos os Fundadores.

**CLÁUSULA 10 — LEI APLICÁVEL E FORO**

10.1. Este acordo é regido pelas leis brasileiras. Fica eleito o foro da Comarca de Lavras/MG, após tentativa de mediação conforme a cláusula 7.

Lavras/MG, 01 de dezembro de 2026.

| Fundador | Assinatura |
|---|---|
| Ezequiel Dominguez Santos | _______________________ |
| Lucas Emanuel Neves de Sousa | _______________________ |
| Nicolas Matheus Lima Oliveira | _______________________ |
| Anthony Jose da Silva | _______________________ |
| **Acomoda UFLA LTDA** (interveniente anuente) | _______________________ |

---

### Apêndice C — Política de Privacidade e Termos de Uso Simulados

> ⚠️ **DOCUMENTO ACADÊMICO SIMULADO — SEM VALOR JURÍDICO.** Texto elaborado para fins exclusivamente didáticos na disciplina de Empreendedorismo em Sistemas de Informação (UFLA, 2026/2), em consonância com a Lei nº 13.709/2018 (LGPD), a Lei nº 12.965/2014 (Marco Civil da Internet) e o Código de Defesa do Consumidor (Lei nº 8.078/1990).

---

#### PARTE I — POLÍTICA DE PRIVACIDADE SIMULADA (ACOMODA UFLA)

**1. Identificação da Controladora e Canal de Privacidade**
A plataforma digital **Acomoda UFLA**, operada na simulação empresarial pela sociedade **ACOMODA UFLA LTDA** (sede simulada em Lavras/MG), compromete-se com a transparência e a proteção dos dados pessoais tratados em suas atividades, nos termos da Lei nº 13.709/2018 (LGPD).
Para o exercício de direitos ou esclarecimentos sobre esta Política, o titular pode contatar o canal de atendimento ao titular / ponto focal de privacidade (Resolução CD/ANPD nº 2/2022) pelo endereço eletrônico simulado **`privacidade@acomodaufla.com.br`**.

**2. Escopo e Diferença entre o MVP Acadêmico e a Versão Comercial**
- **2.1. MVP Acadêmico atual (`https://ez1309.github.io/empreendedorismo/`):** Opera exclusivamente como aplicação web estática no GitHub Pages, com anúncios simulados (`vagas_mock.json`), sem cadastro de usuários, sem banco de dados, sem cookies de rastreamento ou publicidade comportamental. Apenas as preferências locais de interface (`acomoda_dark_mode` e `acomoda_view_mode`) são gravadas no `localStorage` do navegador do visitante.
- **2.2. Versão Comercial Futura:** Caso a plataforma seja lançada comercialmente, aplicar-se-ão integralmente as disposições das cláusulas 3 a 9 a seguir.

**3. Dados Pessoais Coletados (Versão Comercial) e Finalidades**
- **3.1. Estudantes buscadores:** nome e e-mail institucional (`@ufla.br`) para autenticação comunitária e prevenção a perfis falsos; filtros salvos e vagas favoritadas para conveniência de uso.
- **3.2. Ofertantes de moradia (repúblicas e proprietários):** nome do responsável, e-mail de contato, número de telefone/WhatsApp, endereço, valores de aluguel/despesas, regras de convivência e fotografias do imóvel para publicação e exibição dos anúncios.
- **3.3. Anunciantes B2B locais:** razão social, CNPJ, dados de contato do representante comercial e informações fiscais necessárias ao faturamento e à emissão da Nota Fiscal de Serviços Eletrônica (NFS-e) em Lavras/MG.
- **3.4. Registros de acesso e segurança:** endereço IP, data e hora de acesso às aplicações, mantidos para segurança, prevenção a fraudes e cumprimento do art. 15 do Marco Civil da Internet.
- **3.5. Ausência de coleta de dados sensíveis:** O Acomoda UFLA não solicita nem coleta dados pessoais sensíveis (art. 5º, II, da LGPD). Informações como perfil de gênero da vaga (`feminina`, `masculina` ou `mista`) referem-se exclusivamente às regras da moradia anunciada.

**4. Bases Legais para o Tratamento (art. 7º da LGPD)**
Os tratamentos descritos fundamentam-se em: (a) **execução de contrato ou de procedimentos preliminares** (art. 7º, V), para viabilizar contas, anúncios e contratos B2B; (b) **cumprimento de obrigação legal ou regulatória** (art. 7º, II), para guarda de logs de acesso e obrigações fiscais; (c) **legítimo interesse** (art. 7º, IX), para moderação antifraude e métricas agregadas anônimas; e (d) **consentimento do titular** (art. 7º, I), quando houver comunicações opcionais ou alertas solicitados pelo usuário.

**5. Armazenamento Local, Cookies e Redirecionamento Externo**
- **5.1.** A plataforma evita cookies não essenciais. Caso sejam adotados em versão futura para analytics ou preferências, serão informados e submetidos a controle de consentimento.
- **5.2.** Ao clicar em **"Chamar no WhatsApp"**, o usuário é redirecionado para ambiente externo operado pela Meta Platforms (`wa.me`). O Acomoda UFLA não tem acesso ao conteúdo das mensagens trocadas no WhatsApp, aplicando-se a política de privacidade daquele serviço.

**6. Compartilhamento com Operadores e Transferência Internacional**
Os dados não são vendidos a terceiros. Poderão ser processados por operadores estritamente necessários à operação técnica (hospedagem em nuvem, banco de dados, envio de e-mails transacionais e meios de pagamento/NFS-e), vinculados por obrigações contratuais de sigilo e segurança e, quando houver servidores fora do Brasil, em observância ao **art. 33 da LGPD**.

**7. Retenção, Segurança da Informação e Incidentes**
- **7.1.** Dados cadastrais e anúncios permanecem ativos enquanto durar o vínculo ou publicação; logs de acesso são preservados pelo prazo mínimo de **6 meses** (Marco Civil); documentos fiscais pelo prazo legal aplicável (mínimo de 5 anos).
- **7.2.** São adotadas medidas técnicas proporcionais de proteção (criptografia HTTPS/TLS, controle de acesso por menor privilégio e segregação de permissões), em conformidade com o art. 46 da LGPD. Em caso de incidente relevante, a ocorrência será comunicada à ANPD e aos titulares afetados nos termos do art. 48 e da Resolução CD/ANPD nº 15/2024.

**8. Direitos do Titular (art. 18 da LGPD)**
O titular pode solicitar a qualquer momento, pelo canal `privacidade@acomodaufla.com.br`: confirmação de tratamento, acesso aos dados, correção de dados inexatos, anonimização/bloqueio/eliminação de dados desnecessários, portabilidade quando aplicável, informação sobre compartilhamentos e revogação de consentimento. As solicitações serão respondidas em formato simplificado de imediato ou por declaração completa em até **15 dias** (art. 19 da LGPD).

---

#### PARTE II — TERMOS DE USO SIMULADOS (ACOMODA UFLA)

**1. Aceitação e Objeto**
O acesso ou utilização da plataforma **Acomoda UFLA** implica a leitura e concordância com estes Termos de Uso. A plataforma tem por objeto exclusivo a divulgação digital padronizada de vagas em moradias estudantis (repúblicas, apartamentos compartilhados, kitnets e pensionatos) em Lavras/MG, além da exibição de espaços publicitários B2B hiperlocais.

**2. Gratuidade para Estudantes e Modelo de Sustentabilidade**
A navegação, busca, filtragem e contato com ofertantes são **100% gratuitos para estudantes**. Na operação comercial simulada, a plataforma é sustentada por planos de publicidade B2B direcionados a comércios e serviços locais.

**3. CLÁUSULA ESSENCIAL — ISENÇÃO DE INTERMEDIAÇÃO IMOBILIÁRIA**
> **O ACOMODA UFLA NÃO É UMA IMOBILIÁRIA, NÃO ATUA COMO CORRETOR DE IMÓVEIS (SISTEMA COFECI/CRECI) E NÃO INTERMEDEIA LOCAÇÕES.**

- **3.1.** Em estrita coerência com a Cláusula 2ª do Contrato Social Simulado (e exclusão dos CNAEs `6821-8/01` e `6821-8/02`), a plataforma limita-se a atuar como **vitrine/portal de classificados digitais**, fornecendo filtros e contato direto via WhatsApp entre interessados e responsáveis pelas moradias.
- **3.2.** O Acomoda UFLA **não participa** de negociações, vistorias, elaboração ou assinatura de contratos de locação, recebimento de aluguéis, cobrança de taxas de corretagem, guarda de cauções ou resolução de conflitos entre moradores e locadores.
- **3.3.** A veracidade das informações anunciadas, a regularidade documental do imóvel e o cumprimento de eventuais acordos de convivência ou locação são de **responsabilidade exclusiva do anunciante e das partes contratantes**.

**4. Obrigações dos Anunciantes de Moradia e Comércios B2B**
Ao publicar um anúncio, o ofertante declara e compromete-se a:
- **4.1. Transparência financeira:** informar de maneira clara e verdadeira o valor do aluguel base e todas as despesas acessórias conhecidas (condomínio, IPTU, água, energia, internet, gás e taxa de limpeza), além de indicar quando houver custos variáveis ou exigência de caução.
- **4.2. Veracidade e licitude:** publicar apenas vagas reais, com fotos compatíveis e regras de convivência verdadeiras, sendo expressamente vedados anúncios falsos, fraudes de caução antecipada, conteúdo discriminatório ilegal ou violação de direitos de terceiros.
- **4.3. Atualização:** remover ou solicitar a remoção imediata do anúncio assim que a vaga for preenchida.

**5. Deveres de Cautela dos Estudantes Buscadores**
Recomenda-se aos estudantes que: (a) realizem visita presencial ao imóvel (ou videochamada em tempo real) antes de efetuar qualquer pagamento; (b) desconfiem de pedidos de transferência antecipada ou depósito de "reserva/caução" antes da conferência do imóvel e da identidade do locador; e (c) formalizem por escrito as condições de rateio, entrada e saída com a moradia escolhida.

**6. Moderação, Denúncias e Suspensão de Conteúdo**
A plataforma reserva-se o direito de suspender ou excluir, a qualquer tempo e sem aviso prévio, anúncios denunciados por inconsistência financeira, suspeita de golpe, informações enganosas ou violação destes Termos ou da legislação vigente.

**7. Propriedade Intelectual e Independência Institucional em Relação à UFLA**
- **7.1.** O código-fonte do MVP acadêmico é licenciado sob a **Licença MIT** no repositório oficial (`https://github.com/Ez1309/empreendedorismo`). Em eventual versão comercial fechada, a interface, marca, layout e banco de dados constituirão propriedade intelectual exclusiva da **Acomoda UFLA LTDA**, vedada a cópia ou raspagem automatizada (*scraping*) sem autorização.
- **7.2. Independência Institucional:** O **Acomoda UFLA** é uma iniciativa independente desenvolvida por estudantes na disciplina de Empreendedorismo em Sistemas de Informação, **não possuindo vínculo administrativo, financeiro ou chancela oficial da Universidade Federal de Lavras (UFLA)**. Em caso de operação comercial real, a marca definitiva observará a Lei da Propriedade Industrial (Lei nº 9.279/1996, art. 124, IV) e eventual autorização institucional ou adoção de denominação própria (Tópico 30).

**8. Limitação de Responsabilidade e Foro**
Nos limites permitidos pela legislação brasileira, o Acomoda UFLA não se responsabiliza por prejuízos decorrentes de negociações realizadas diretamente fora da plataforma, indisponibilidade temporária de infraestrutura ou declarações inverídicas de terceiros anunciantes. Fica eleito o foro da **Comarca de Lavras/MG** para dirimir eventuais controvérsias oriundas destes Termos.
