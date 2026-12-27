# Juliano Vince de Campos

**Cibersegurança e IA aplicada em ambientes financeiros regulados** · **Operações, Service Desk e Infraestrutura (SRE)** · **Execução técnica e gestão**

Arquitetura, segurança e confiabilidade em fintech e banking sob regulação. 20 anos em tecnologia, 9 deles em cibersegurança. O que está aqui roda com um comando, em máquina limpa, sem chave de API e sem conta em nuvem.

<a href="https://julianovincedecampos.com/"><img src="https://img.shields.io/badge/Bio-julianovincedecampos.com-0D1117?style=for-the-badge" alt="Bio profissional de Juliano Vince de Campos" /></a>
<a href="https://www.linkedin.com/in/julianovincecampos/"><img src="https://img.shields.io/badge/LinkedIn-julianovincecampos-0A66C2?style=for-the-badge" alt="LinkedIn de Juliano Vince de Campos, arquiteto de software e cibersegurança" /></a>

[![Abrir o Certinel, laboratório de validade de certificados X.509](assets/certinel-capa-v1.svg)](https://julianovincecampos.github.io/certinel/)

**Certinel.** Um certificado pode estar dentro da validade e ainda assim não abrir com a senha configurada. Na demonstração, o mesmo PFX tem dois resultados: com a senha correta, restam 45 dias; quando a leitura falha, a data fica desconhecida. Experimente mudar o prazo de aviso de 30 para 60 dias e veja o certificado legível passar de **em dia** para **alerta**.

Para verificar material próprio, a CLI lê o arquivo na sua máquina e confere se a chave corresponde ao certificado. O site não recebe o arquivo nem a senha.

**[Experimentar no navegador](https://julianovincecampos.github.io/certinel/)** · [Código e diagramas](https://github.com/JulianoVinceCampos/certinel)

<table>
<tr>
<td width="30%" valign="top">

**Base**<br/>
Brasil · Brasília · São Paulo · Goiás

</td>
<td width="44%" valign="top">

**Setores**<br/>
Banking · fintech · pagamentos e POS · marketplace · Autoridade Certificadora e certificação digital · varejo · telecom · governança de TI e ITSM · tributação fiscal

</td>
<td width="26%" valign="top">

**Todo repositório**<br/>
Commit assinado, histórico linear

</td>
</tr>
</table>

<sub>✡︎ <strong>אֱמֶת</strong></sub><br/>
<sub><em>emet</em>, verdade. O que um sistema diz quando ninguém está olhando.</sub>

---

## Projetos em destaque

### [llm-eval-gate](https://github.com/JulianoVinceCampos/llm-eval-gate)

[![Tela do llm-eval-gate](assets/llm-eval-gate-tela.png)](https://github.com/JulianoVinceCampos/llm-eval-gate)

Gate de CI que reprova o pull request quando a qualidade da saída de um LLM regride. O candidato é medido contra um baseline determinístico de regras, em splits sintéticos com resposta conhecida, e o veredito sai em três estados: passa, reprova ou inconclusivo, quando a amostra não sustenta conclusão.

A decisão usa não inferioridade com o score de Tango. Na calibração, a aprovação indevida de uma regressão do tamanho da margem ficou em 5,8%, contra 32,5% do bootstrap percentil. As regras acertam 100% no split do template e 47,3% no split difícil, que é o espaço que o modelo precisa provar que ocupa. 257 testes, zero dependência de runtime, e o PR roda em replay de cassette gravada, sem chamar modelo.

<a href="https://github.com/JulianoVinceCampos/llm-eval-gate/actions"><img src="https://img.shields.io/github/actions/workflow/status/JulianoVinceCampos/llm-eval-gate/pr-ci.yml?style=flat-square&labelColor=0D1117&label=CI" alt="Status do pipeline de integracao continua do llm-eval-gate" /></a>
<img src="https://img.shields.io/github/last-commit/JulianoVinceCampos/llm-eval-gate?style=flat-square&labelColor=0D1117&label=%C3%BAltimo%20commit" alt="Data do ultimo commit no llm-eval-gate" />
<img src="https://img.shields.io/github/commit-activity/y/JulianoVinceCampos/llm-eval-gate?style=flat-square&labelColor=0D1117&label=commits%2Fano" alt="Commits por ano no repositorio llm-eval-gate" />

### [shomer-gate](https://github.com/JulianoVinceCampos/shomer-gate)

[![Tela do shomer-gate](assets/shomer-gate-tela.png)](https://julianovincecampos.github.io/shomer-gate/)


Porteiro de guardrail para tráfego de LLM. Todo prompt que chega é texto não confiável, e o shomer-gate decide o que fazer com cada um antes de qualquer modelo ser chamado. Baseline determinístico de regras, veredito em três estados (permite, revisa ou bloqueia) e cada decisão nomeia a regra que disparou e o trecho exato que casou. Toda decisão é selada num ledger encadeado por HMAC, à prova de adulteração.

Sobre o ground truth plantado, recall de 100% e zero falso positivo em 42 prompts rotulados, com veredito em menos de um milissegundo e sem chamar modelo. Console com editor de cenário, métricas ao vivo e ledger, com **[demo no ar](https://julianovincecampos.github.io/shomer-gate/)** rodando no próprio navegador, sem dependência de runtime no motor.

<a href="https://github.com/JulianoVinceCampos/shomer-gate/actions"><img src="https://img.shields.io/github/actions/workflow/status/JulianoVinceCampos/shomer-gate/ci.yml?style=flat-square&labelColor=0D1117&label=CI" alt="Status do pipeline de integracao continua do shomer-gate" /></a>
<img src="https://img.shields.io/github/last-commit/JulianoVinceCampos/shomer-gate?style=flat-square&labelColor=0D1117&label=%C3%BAltimo%20commit" alt="Data do ultimo commit no shomer-gate" />
<img src="https://img.shields.io/github/commit-activity/y/JulianoVinceCampos/shomer-gate?style=flat-square&labelColor=0D1117&label=commits%2Fano" alt="Commits por ano no repositorio shomer-gate" />

### [postmortem-miner](https://github.com/JulianoVinceCampos/postmortem-miner)

[![Tela do postmortem-miner](assets/postmortem-miner-tela.png)](https://postmortem-miner.onrender.com/)


Histórico de incidente virando decisão de triagem. Minera padrão recorrente em postmortem e devolve a árvore de decisão que um plantonista usa às 3h da manhã. Baseline determinístico primeiro, modelo depois, e só se a medição mostrar ganho.

Na base de referência, 8 padrões explicam 90% de 20 incidentes, com triagem em 15 ms e profundidade de árvore 4.

<a href="https://github.com/JulianoVinceCampos/postmortem-miner/actions"><img src="https://img.shields.io/github/actions/workflow/status/JulianoVinceCampos/postmortem-miner/pr-ci.yml?style=flat-square&labelColor=0D1117&label=CI" alt="Status do pipeline de integracao continua do postmortem-miner" /></a>
<img src="https://img.shields.io/github/last-commit/JulianoVinceCampos/postmortem-miner?style=flat-square&labelColor=0D1117&label=%C3%BAltimo%20commit" alt="Data do ultimo commit no postmortem-miner" />
<img src="https://img.shields.io/github/commit-activity/y/JulianoVinceCampos/postmortem-miner?style=flat-square&labelColor=0D1117&label=commits%2Fano" alt="Commits por ano no repositorio postmortem-miner" />

### [shomer-oncall](https://github.com/JulianoVinceCampos/shomer-oncall)

[![Tela do shomer-oncall](assets/shomer-oncall-tela.png)](https://julianovincecampos.github.io/shomer-oncall/)


Escala de plantão que respeita calendário hebraico sem penalizar ninguém. As fronteiras de turno saem de *zmanim* astronômicos calculados na hora, não de tabela chumbada. O allocator reparte carga ponderada entre quem observa e quem não, e prova a justiça com métrica.

Numa escala de 92 dias, índice de justiça de Jain 0,9998, spread de carga 1,0 e nenhuma violação de restrição. Calendário hebraico e *zmanim* implementados do zero, com zero dependência de runtime.

<a href="https://github.com/JulianoVinceCampos/shomer-oncall/actions"><img src="https://img.shields.io/github/actions/workflow/status/JulianoVinceCampos/shomer-oncall/ci.yml?style=flat-square&labelColor=0D1117&label=CI" alt="Status do pipeline de integracao continua do shomer-oncall" /></a>
<img src="https://img.shields.io/github/last-commit/JulianoVinceCampos/shomer-oncall?style=flat-square&labelColor=0D1117&label=%C3%BAltimo%20commit" alt="Data do ultimo commit no shomer-oncall" />
<img src="https://img.shields.io/github/commit-activity/y/JulianoVinceCampos/shomer-oncall?style=flat-square&labelColor=0D1117&label=commits%2Fano" alt="Commits por ano no repositorio shomer-oncall" />

### [iam-governance-lab-web](https://github.com/JulianoVinceCampos/iam-governance-lab-web)

[![Tela do iam-governance-lab-web](assets/iam-governance-lab-web-tela.png)](https://iam-governance-lab-web.onrender.com/)


Governança de acesso que nomeia a procedência de cada achado. SoD, privilege reachability cross-account, ciclo JML e recertification sobre dataset sintético multi-conta. Cada violação diz quais dois entitlements colidem e qual cadeia de grupo os trouxe. Cada escalonamento imprime o caminho inteiro, aresta por aresta.

No dataset sintético, 37 violações de SoD em 4 severidades, 12 caminhos de escalonamento cross-account e 9 alvos sensíveis alcançáveis. Dashboard interativo, editor de cenário e restore em um clique, com **[demo no ar](https://iam-governance-lab-web.onrender.com)**. CI com Semgrep, CodeQL e pip-audit.

<a href="https://github.com/JulianoVinceCampos/iam-governance-lab-web/actions"><img src="https://img.shields.io/github/actions/workflow/status/JulianoVinceCampos/iam-governance-lab-web/ci.yml?style=flat-square&labelColor=0D1117&label=CI" alt="Status do pipeline de integracao continua do iam-governance-lab-web" /></a>
<img src="https://img.shields.io/github/last-commit/JulianoVinceCampos/iam-governance-lab-web?style=flat-square&labelColor=0D1117&label=%C3%BAltimo%20commit" alt="Data do ultimo commit no iam-governance-lab-web" />
<img src="https://img.shields.io/github/commit-activity/y/JulianoVinceCampos/iam-governance-lab-web?style=flat-square&labelColor=0D1117&label=commits%2Fano" alt="Commits por ano no repositorio iam-governance-lab-web" />

### [observability-governance-lab](https://github.com/JulianoVinceCampos/observability-governance-lab)

[![Tela do observability-governance-lab](assets/observability-governance-lab-tela.png)](https://observability-governance-lab-v8yr.onrender.com/)


Framework de governança virando controle executável. ITIL 4 e COBIT 2019 normalmente rendem documento de aderência. Aqui cada exigência é uma função pura que lê inventário de observabilidade e devolve verdict, com a evidência crua que sustentou a conclusão anexada.

30 controles, 16 deles obrigatórios, cobrindo 7 práticas ITIL e 9 objetivos COBIT. Um único MUST reprovado trava a prática no nível 1 e o controle responsável é nomeado, em vez de diluído numa média que esconde o problema. SKIP nunca conta como PASS, e todo waiver exige dono e validade. Dashboard com editor de cenário e **[demo no ar](https://observability-governance-lab-v8yr.onrender.com)**, sem dependência de runtime nem build step. Release com SBOM e atestação de proveniência.

<a href="https://github.com/JulianoVinceCampos/observability-governance-lab/actions"><img src="https://img.shields.io/github/actions/workflow/status/JulianoVinceCampos/observability-governance-lab/pr-ci.yml?style=flat-square&labelColor=0D1117&label=CI" alt="Status do pipeline de integracao continua do observability-governance-lab" /></a>
<img src="https://img.shields.io/github/last-commit/JulianoVinceCampos/observability-governance-lab?style=flat-square&labelColor=0D1117&label=%C3%BAltimo%20commit" alt="Data do ultimo commit no observability-governance-lab" />
<img src="https://img.shields.io/github/commit-activity/y/JulianoVinceCampos/observability-governance-lab?style=flat-square&labelColor=0D1117&label=commits%2Fano" alt="Commits por ano no repositorio observability-governance-lab" />

<details>
<summary><strong>Em construção</strong>, cada um ligado a uma competência específica</summary>

<br/>

| Projeto | Domínio | O que resolve |
|---|---|---|
| `ledger-forensics` | Criptografia aplicada e PKI | Detecção de fraude em escrituração com ground truth injetado, cadeia de hash tamper-evident, validação de XMLDSig e Autoridade Certificadora de teste própria |
| `dora-lens` | Gestão de engenharia com dado | As cinco métricas DORA direto da API do GitHub, com cada definição e cada caso de borda escritos, para o número significar a mesma coisa em toda leitura |
| `bulk-ingest-lab` | Performance em stack legada | Ingestão monolítica virando streaming com chunking transacional, medida em JMH e com gate de regressão de memória |

</details>

---

## O padrão de engenharia

Todo repositório nasce com a mesma esteira, e ela é bloqueante. A cobertura tem ratchet, ou seja, só sobe. CodeQL bloqueia merge.

```mermaid
flowchart LR
  A["Sanitização de segredo"] --> B["Lint e format"]
  B --> C["Teste em matriz de versão"]
  C --> D["Cobertura com ratchet"]
  D --> E["SAST Semgrep"]
  E --> F["CodeQL bloqueante"]
  F --> G["SCA de dependência"]
  G --> H["Quality gate SonarQube"]
  H --> I["SBOM"]
  I --> J["Atestação de proveniência"]
  J --> K["Merge liberado"]
```

---

## Impacto em produção

| Frente | Resultado |
|---|---|
| **Operações, Service Desk e Infraestrutura (SRE)**<br/><sub>CRDC</sub> | **Mais de R$ 1 milhão economizados por ano** no total da operação, incluindo **R$ 376 mil por ano** em oportunidades de FinOps identificadas por recurso em 29 contas AWS · mais de 15 sistemas próprios em produção · gerência atual com **23 pessoas** no total |
| **Pagamentos** <br/><sub>PagoNxt / Santander</sub> | Sucesso transacional de **65% para 92%** em 8 meses · MTTR de **2h40 para 18 min** · falhas críticas **-60%** |
| **Engenharia e DORA** <br/><sub>Luby</sub> | Cobertura de teste **0 para 82%** em 3 meses · lead time **14 dias para 2** · cycle time **5 dias para 8h** · change failure rate **25% para 5%** |
| **IAM e IGA** <br/><sub>Creditas</sub> | **-45%** em acesso acima do necessário · provisionamento de dias para horas (**-60%**) · **-28%** em incidente de autenticação e permissão |
| **Segurança em banking** <br/><sub>Itaú Unibanco</sub> | **-42%** em privilégio excessivo · remoção de acesso de 5 dias para **menos de 48h** · **-33%** no esforço de auditoria BACEN e LGPD |
| **Mobile em escala LATAM** <br/><sub>Mercado Pago</sub> | Falhas críticas **-55%** · MTTR **-60%** · incidente em produção **-40%**, em 4 países |
| **FinOps e arquitetura** <br/><sub>Compass UOL</sub> | Custo de cloud **-20% a -35%** mantendo alta disponibilidade |

<sub>O contexto de cada frente está no <a href="https://www.linkedin.com/in/julianovincecampos/">LinkedIn</a>.</sub>

---

## Domínios técnicos

Cada mapa abaixo é uma frente que eu opero. Estão como diagrama e não como lista porque a relação entre os elementos é parte da competência.

### Cibersegurança e identidade

```mermaid
flowchart TD
  ID["Identidade e acesso"] --> IGA["IAM e IGA em SailPoint"]
  ID --> SSO["SSO com SAML, OAuth 2.0 e OIDC"]
  ID --> PAM["PAM para acesso privilegiado"]

  IGA --> JML["Ciclo JML: joiner, mover, leaver"]
  IGA --> MODELO["Modelo de autorização"]
  MODELO --> RBAC["RBAC por grupo"]
  MODELO --> ABAC["ABAC por atributo"]
  IGA --> REV["Access review e recertificação"]
  REV --> SOD["Segregação de funções e SoD"]

  APP["AppSec e DevSecOps"] --> TM["Threat modeling"]
  APP --> SSDLC["SSDLC com gate de merge"]
  SSDLC --> SAST["SAST"]
  SSDLC --> DAST["DAST"]
  SSDLC --> SCA["SCA"]
  APP --> ZT["Zero Trust"]
  APP --> CRIPTO["TLS 1.3, mTLS e certificate pinning"]

  CONF["Conformidade regulada"] --> N1["ISO 27001 e PCI-DSS"]
  CONF --> N2["LGPD e NIST CSF"]
  CONF --> N3["BACEN, COBIT e ITIL"]
```

### IA aplicada, com guardrail e medição

```mermaid
flowchart LR
  IN["Entrada do usuário"] --> GUARD["Guardrail de entrada"]
  GUARD -->|"bloqueia prompt injection"| NEG["Recusa registrada"]
  GUARD --> RAG["RAG sobre base própria"]
  RAG --> AG["Agente com orquestração auditável"]
  AG --> MCP["MCP federando ferramenta"]
  AG --> BASE["Baseline determinístico"]
  BASE --> CMP["Comparação contra baseline"]
  CMP --> HUM["Gate humano"]
  HUM --> LED["Ledger de decisão"]
  LED --> OPS["LLMOps e MLOps: custo, latência e variância"]
  OPS --> EVAL["Gate de regressão de qualidade"]

  AG --> PROV["Provedor de modelo"]
  PROV --> BR["AWS Bedrock"]
  PROV --> OA["OpenAI"]
  PROV --> AN["Anthropic"]
  AG --> ORQ["Orquestração"]
  ORQ --> LC["LangChain"]
  ORQ --> N8["n8n"]
  ORQ --> SPEC["Spec-driven development"]
```

### Plataforma e confiabilidade

```mermaid
flowchart LR
  subgraph OBS["Confiabilidade e observabilidade"]
    SLI["SLI e SLO"] --> INC["Incident response"]
    INC --> PM["Postmortem e MTTR"]
    PM --> DORA["Métricas DORA"]
    DD["Datadog: APM, log e métrica"] --> SLI
  end

  subgraph INFRA["Infraestrutura"]
    AWS["AWS"] --- AZ["Azure"]
    K8S["Kubernetes e Docker"] --> TF["Terraform"]
    TF --> GHA["GitHub Actions"]
  end

  subgraph DEP["Entrega"]
    CAN["Deploy canary"] --> BG["Blue-green"]
    BG --> RB["Rollback"]
  end

  INFRA --> DEP
  DEP --> OBS
```

### Arquitetura e engenharia de gestão

```mermaid
flowchart TD
  ARQ["Arquitetura de software"] --> LIMPA["Clean Architecture e Hexagonal"]
  ARQ --> DOM["DDD e SOLID"]
  ARQ --> DIST["Microsserviços e event-driven"]
  LIMPA --> STACK["Java e Java EE, Kotlin, Spring, Python"]
  DIST --> STACK
  STACK --> MOB["Mobile nativo Android e iOS"]

  GEST["Engenharia de gestão"] --> TIME["Times de 10 a 15 pessoas na gestão de engenharia"]
  GEST --> MET["OKR e DORA reportados a C-Level"]
  GEST --> PES["1:1, PDI e trilha de carreira"]
  GEST --> QUAL["Recrutamento e code review"]
```

---

Na gerência atual da CRDC são 23 pessoas no total. Na experiência de gestão de engenharia, times de 10 a 15 pessoas.

## Como eu construo

Quatro decisões aparecem em tudo que eu entrego, e são o que eu levo para um time.

<table>
<tr>
<td width="50%" valign="top">

**Baseline determinístico antes de qualquer IA**

Primeiro a solução explicável, depois a medição de quanto o modelo agrega sobre ela. Nessa ordem. Num incidente às 3h da manhã, o que serve é uma conclusão com a qual se pode discutir, não um score no qual se precisa acreditar.

</td>
<td width="50%" valign="top">

**Ground truth plantado de propósito**

Os geradores de dado sintético injetam o problema que a detecção precisa achar, e é isso que torna precisão e recall calculáveis em vez de estimados.

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Escopo declarado antes da conclusão**

O que o modelo não avalia fica escrito acima do resultado. Limite conhecido é engenharia, limite implícito é armadilha para quem lê depois.

</td>
<td width="50%" valign="top">

**Segurança como propriedade da arquitetura**

Não etapa, não checklist, não gate no fim da esteira. Quando ela só aparece antes do deploy, o custo de mudar já está travado.

</td>
</tr>
</table>

---

## Trajetória

**Hoje**, Gerente de Operações, Service Desk e Infraestrutura (SRE) na **CRDC | Central de Registros**, em ambiente financeiro regulado. Operação, confiabilidade, cibersegurança e IA aplicada com medição, gate e trilha de auditoria. Em paralelo, fundador e CTO da **Ohr AI**, em meio período, presente em mais de 20 empresas, com automação de processos por agentes auditáveis.

**Antes**: Luby · Creditas · Compass UOL · PicPay · PagoNxt (Santander) · Mercado Pago · Itaú Unibanco · Foursys · Soluti (Autoridade Certificadora).

**Da camada física à governança.** Comecei em suporte N1, N2 e N3 em telecom, passei por gestão de infraestrutura on-premise, desenvolvimento backend, mobile Android e iOS, e entrei em cibersegurança numa Autoridade Certificadora, onde confiança, criptografia e conformidade *são* o produto. Camada por camada, do hardware ao código à governança. É daí que vem a leitura de ponta a ponta.

---

## Formação e certificações

<table>
<tr>
<td width="55%" valign="top">

**Formação**

**Cambridge AI Leadership Programme**<br/>
<sub>University of Cambridge, 2026</sub>

**Pós-graduação em Cibersegurança e Governança de Dados**<br/>
<sub>PUC Minas</sub>

**MBA em IA, Data Science e Big Data**<br/>
<sub>PUC-RS</sub>

**Especialização em Gestão de Engenharia**<br/>
<sub>PUC Minas</sub>

**Bacharelado em Sistemas de Informação**<br/>
<sub>PUC Goiás</sub>

</td>
<td width="45%" valign="top">

**Certificações**

AWS Certified AI Practitioner<br/>
<sub>Fundamentos de IA e serviços gerenciados em AWS</sub>

Oracle Certified Java Programmer<br/>
<sub>Linguagem Java e plataforma JVM</sub>

ITIL v3 Foundation<br/>
<sub>Gerenciamento de serviço de TI</sub>

EXIN ISO/IEC 27002<br/>
<sub>Controles de segurança da informação</sub>

COBIT<br/>
<sub>Governança e auditoria de TI</sub>

</td>
</tr>
</table>

---

<sub>✡︎ <strong>בְּעֶזְרַת הַשֵּׁם</strong></sub><br/>
<sub>Brasil, SP e GO · <a href="https://julianovincedecampos.com/">julianovincedecampos.com</a> · <a href="https://www.linkedin.com/in/julianovincecampos/">LinkedIn</a> · Perfil anterior: <a href="https://github.com/JulianoVince">@JulianoVince</a></sub>
