# CardioIA - Fase 1: Batimentos de Dados | FIAP

## 🌐 Links Importantes

**[📊 Dataset Numérico (Google Drive)](https://drive.google.com/file/d/1AIm__3WabL0gwBfku_PQQqjZkO7vEUF3/view?usp=sharing)**

**[🖼️ Imagens ECG (Google Drive)](https://drive.google.com/file/d/1fE9lHiQxVcQ9jISfM8YG6PEhSYgm3ZNs/view?usp=sharing)**

---

## 📋 Sobre o Projeto

O **CardioIA** é um projeto acadêmico do curso de IA da FIAP que simula o ecossistema de uma cardiologia moderna, integrando dados clínicos, modelos de Machine Learning, Visão Computacional, IoT e agentes inteligentes.

Na **Fase 1 – Batimentos de Dados**, o objetivo é levantar, organizar e preparar três tipos de dados fundamentais (numéricos, textuais e visuais) que alimentarão os módulos inteligentes do CardioIA nas fases seguintes.

## 👨‍💻 Integrantes do Grupo
- **Italo Domingues** – RM: 561787
- **Maison Wendrel Bezerra Ramos** – RM: 565616

---

## 📁 Estrutura do Repositório

```
CardioIA/
├── README.md                                   # Documentação do projeto
├── dados_cardio_iot.csv                        # Dataset numérico (150 pacientes)
├── docs/                                       # Textos para NLP
│   ├── texto1_prevalencia_dcv_idosos.txt       # Artigo SciELO (2019)
│   └── texto2_dcv_fatores_risco_cognicao.txt   # Artigo PePSIC/BVS (2017)
└── .gitignore
```

---

## 📊 Parte 1 – Dados Numéricos (IoT)

### Descrição

Dataset simulado com **150 registros** de pacientes cardíacos, contendo 22 variáveis clínicas. Os dados foram gerados com correlações realistas — por exemplo, pacientes com mais fatores de risco (idade avançada, hipertensão, diabetes, tabagismo) possuem maior probabilidade de diagnóstico de doença cardíaca.

**Link para download:** [Google Drive](https://drive.google.com/file/d/1AIm__3WabL0gwBfku_PQQqjZkO7vEUF3/view?usp=sharing)

### Variáveis do Dataset

| Categoria | Variáveis | Relevância Clínica |
|---|---|---|
| **Demográficas** | id_paciente, idade, sexo | Idade e sexo são fatores de risco não modificáveis; essenciais para estratificação de risco cardiovascular |
| **Sinais Vitais** | pressao_sistolica, pressao_diastolica, frequencia_cardiaca | Hipertensão é o principal fator de risco para AVC e infarto; frequência cardíaca alterada indica arritmias |
| **Exames Laboratoriais** | colesterol_total, colesterol_hdl, colesterol_ldl, triglicerides, glicemia_jejum, imc | Perfil lipídico e glicêmico são preditores diretos de aterosclerose e doença coronariana |
| **Fatores de Risco** | tabagismo, diabetes, historico_familiar_cardiaco, atividade_fisica | Fatores modificáveis e não modificáveis que compõem escores de risco como o de Framingham |
| **Sintomas** | dor_toracica, falta_de_ar, palpitacoes, tontura | Sintomas-chave para triagem e classificação de urgência cardiológica |
| **Diagnóstico** | resultado_ecg, doenca_cardiaca | Variáveis-alvo para modelos preditivos de ML e classificação binária |

### Justificativa para IA

Essas variáveis são fundamentais para treinar modelos de **classificação** (predição de doença cardíaca), **clusterização** (agrupamento de perfis de risco) e **regressão** (estimativa de risco cardiovascular). A combinação de fatores de risco, sintomas e exames permite que algoritmos de ML identifiquem padrões complexos que auxiliam na triagem e diagnóstico precoce.

---

## 📝 Parte 2 – Dados Textuais (NLP)

### Descrição

Dois artigos científicos em português, obtidos de fontes acadêmicas reconhecidas (SciELO e BVS), armazenados na pasta `docs/`.

### Textos Coletados

| Arquivo | Título | Fonte | Ano |
|---|---|---|---|
| `texto1_prevalencia_dcv_idosos.txt` | Análise da prevalência de doenças cardiovasculares e fatores associados em idosos, 2000-2010 | SciELO – Ciência & Saúde Coletiva | 2019 |
| `texto2_dcv_fatores_risco_cognicao.txt` | Doenças Cardiovasculares: Fatores de Risco e Cognição | PePSIC/BVS – Rev. Neuropsicologia Latinoamericana | 2017 |

### Como esses textos podem ser explorados por NLP

- **Extração de entidades médicas (NER):** Identificação automática de nomes de doenças (hipertensão, diabetes, aterosclerose), medicamentos, sintomas e fatores de risco mencionados nos textos.
- **Análise de sentimentos e tom clínico:** Avaliação do tom utilizado em artigos científicos para distinguir linguagem de alerta, prevenção ou descrição neutra de condições clínicas.
- **Classificação de tópicos:** Categorização automática de trechos por tema — fatores de risco, prevalência, diagnóstico, cognição, tratamento — útil para organizar grandes volumes de literatura médica.
- **Sumarização automática:** Geração de resumos concisos a partir de textos longos, facilitando a revisão rápida de evidências clínicas por profissionais de saúde.
- **Extração de relações:** Identificação de relações causa-efeito (ex: "hipertensão → AVC", "tabagismo → declínio cognitivo") para construir grafos de conhecimento médico.

Essas análises são relevantes pois permitem que o CardioIA processe e compreenda literatura médica de forma automatizada, apoiando profissionais de saúde na tomada de decisão baseada em evidências.

---

## 🖼️ Parte 3 – Dados Visuais (Visão Computacional)

### Descrição

Conjunto de **1.376 imagens de ECG (Eletrocardiograma)** em formato `.jpg`, obtidas de dataset público para fins acadêmicos e de pesquisa. As imagens estão organizadas em conjuntos de treino e teste com 4 categorias clínicas.

**Origem dos dados:** [ECG Images Dataset of Cardiac Patients – Kaggle/Mendeley Data](https://www.kaggle.com/datasets/evilspirit05/ecg-analysis)

**Arquivo local:** `ECG.zip`

**Link para download:** [Google Drive](https://drive.google.com/file/d/1fE9lHiQxVcQ9jISfM8YG6PEhSYgm3ZNs/view?usp=sharing)

### Categorias das Imagens

| Categoria | Quantidade | Descrição |
|---|---|---|
| **Myocardial Infarction Patients** | 240 × 2 (train/test) | ECGs de pacientes com infarto agudo do miocárdio |
| **History of MI** | 172 × 2 (train/test) | ECGs de pacientes com histórico prévio de infarto |
| **Abnormal Heartbeat** | 233 × 2 (train/test) | ECGs com arritmias e batimentos anormais |
| **Normal Person** | 284 × 2 (train/test) | ECGs de pessoas saudáveis (controle) |

### Como essas imagens podem ser analisadas por Visão Computacional

- **Detecção de padrões:** Algoritmos de CNN (Redes Neurais Convolucionais) podem identificar automaticamente padrões normais e anormais nos traçados de ECG, como arritmias, bloqueios e isquemias.
- **Identificação de bordas e segmentação:** Técnicas de processamento de imagem permitem segmentar as ondas P, QRS e T do eletrocardiograma, facilitando medições automáticas de intervalos e amplitudes.
- **Reconhecimento de anomalias:** Modelos treinados podem classificar imagens de ECG em categorias como normal, infarto do miocárdio, fibrilação atrial e outras condições, atuando como ferramenta de triagem automatizada.
- **Transfer Learning:** Modelos pré-treinados (ResNet, VGG, EfficientNet) podem ser adaptados para classificação de ECG com poucos dados, acelerando o desenvolvimento de soluções.

Essas análises são fundamentais para o CardioIA pois viabilizam a **triagem automatizada** de exames cardiológicos, reduzindo o tempo de análise e ampliando o acesso ao diagnóstico em regiões com escassez de especialistas.

---

## 🔒 Governança de Dados e Considerações Éticas

- **Dados numéricos:** Totalmente simulados, sem informações de pacientes reais, eliminando riscos de privacidade (LGPD).
- **Dados textuais:** Artigos científicos de acesso aberto, com citação adequada das fontes e autores.
- **Dados visuais:** Provenientes de datasets públicos disponibilizados para fins de pesquisa acadêmica.
- **Viés:** O dataset simulado foi gerado com distribuições balanceadas de sexo e faixas etárias variadas para minimizar viés de representação. No entanto, é importante validar os modelos com dados reais diversificados nas fases seguintes.

---

## 📄 Licença

Este projeto está sob a licença MIT.

---

**CardioIA** - Inteligência Artificial aplicada à Cardiologia
