# Aprendizado Prático de Deep Learning e CNNs com PyTorch

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C?logo=pytorch&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)

Trilha progressiva de experimentos em **Deep Learning** com **PyTorch**, partindo de uma rede MLP clássica e fundamentos de tensores/autograd até redes neurais convolucionais (CNNs), *data augmentation*, validação e arquitetura **ResNet**.

## Sumário

- [Contexto e objetivo](#contexto-e-objetivo)
- [Trilha de evolução (Arquitetura de estudo)](#trilha-de-evolução-arquitetura-de-estudo)
- [Principais decisões técnicas](#principais-decisões-técnicas)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Tecnologias e bibliotecas](#tecnologias-e-bibliotecas)
- [Como rodar localmente](#como-rodar-localmente)
- [Resultados e artefatos](#resultados-e-artefatos)
- [Possíveis melhorias futuras](#possíveis-melhorias-futuras)
- [Licença](#licença)

---

## Contexto e objetivo

Compreender na prática como arquiteturas modernas de visão computacional e redes neurais funcionam por baixo dos panos é essencial para aplicar Deep Learning com senso crítico em problemas reais (como classificação de sinais e imagens em projetos de pesquisa). Este repositório reúne notebooks organizados em ordem crescente de complexidade para consolidar a base matemática e prática em **PyTorch** antes de partir para experimentos aplicados maiores.

---

## Trilha de evolução (Arquitetura de estudo)

```mermaid
flowchart LR
    A["01_MLP\n(Rede totalmente conectada)"] --> B["02_pytorch\n(Tensores e Autograd)"]
    B --> C["02_pytorch\n(Regressão e FNN)"]
    C --> D["03_CNN\n(Convoluções e Checkpoints)"]
    D --> E["03_CNN\n(Data Augmentation e Validação)"]
    E --> F["03_CNN\n(Arquitetura ResNet)"]
```

---

## Principais decisões técnicas

- **Progressão modular por pasta (`01_MLP` → `02_pytorch` → `03_CNN`):** separa fundamentos de diferenciação automática (`autograd`) da camada de modelagem convolucional, facilitando revisar cada conceito isoladamente.
- **Uso de checkpoints e separação de validação (`02_dados_checkpoints.ipynb`, `04_val.ipynb`):** boas práticas desde os primeiros experimentos para evitar perda de progresso em treinamentos longos e monitorar *overfitting*.
- **Controle de artefatos pesados via `.gitignore`:** pesos de modelo (`.pt`, `.pth`, `.ckpt`, `.h5`) e datasets locais (`data/`, `datasets/`) são ignorados para manter o repositório leve e reprodutível.

---

## Estrutura do repositório

| Diretório / Arquivo | Conteúdo |
| :--- | :--- |
| `01_MLP/01_MLP.ipynb` | Implementação e estudo de *Multi-Layer Perceptron* (MLP). |
| `02_pytorch/01_tensors.ipynb` | Operações fundamentais com tensores no PyTorch. |
| `02_pytorch/02_autograd.ipynb` | Diferenciação automática e grafos computacionais. |
| `02_pytorch/03_regressao.ipynb` | Treinamento de regressão com otimização via gradiente. |
| `02_pytorch/04_FNN.ipynb` | Rede neural *feedforward* (FNN) completa. |
| `03_CNN/01_CNN.ipynb` | Construção de uma rede neural convolucional (CNN). |
| `03_CNN/02_dados_checkpoints.ipynb` | Fluxo de carregamento de dados e salvamento de checkpoints. |
| `03_CNN/03_data_aug.ipynb` | Técnicas de *data augmentation* para generalização. |
| `03_CNN/04_val.ipynb` | Loop de validação e acompanhamento de desempenho. |
| `03_CNN/05_resnet.ipynb` | Estudo e aplicação de arquitetura residual (**ResNet**). |
| `03_CNN/statquest_convolutional_neural_networks_v1.ipynb` | Notebook de estudo complementar sobre CNNs. |
| `requirements.txt` | Dependências Python do ambiente. |

---

## Tecnologias e bibliotecas

- **Linguagem:** Python 3.10+
- **Deep Learning:** `torch`, `torchvision`
- **Dados e ML auxiliar:** `numpy`, `pandas`, `scikit-learn`
- **Visualização:** `matplotlib`, `seaborn`
- **Ambiente interativo:** Jupyter Notebook

---

## Como rodar localmente

### Pré-requisitos
- Python **3.10+** instalado (GPU CUDA opcional para acelerar o módulo `03_CNN`).
- **Variáveis de ambiente:** este projeto **não requer arquivo `.env`** nem chaves de API.

### Instalação e execução

```bash
# 1. Clonar o repositório
git clone https://github.com/raonytog/CNN-learning.git
cd CNN-learning

# 2. Criar e ativar o ambiente virtual
python3 -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate   # Windows

# 3. Instalar dependências
pip install -r requirements.txt

# 4. Iniciar o Jupyter Notebook
jupyter notebook
```

Abra os notebooks em ordem numérica (`01_MLP` → `02_pytorch` → `03_CNN`).

---

## Resultados e artefatos

Este é um repositório de **estudo e experimentação prática**; as curvas de perda, acurácia e visualizações são geradas diretamente nas saídas de cada notebook ao longo da trilha (desde regressão linear e FNN até CNNs com *data augmentation*, validação dedicada e ResNet).

---

## Possíveis melhorias futuras

- Extrair os loops de treino/validação reutilizáveis para módulos Python em `src/` com tipagem e testes básicos.
- Adicionar registro estruturado de experimentos (ex.: MLflow ou TensorBoard) para comparar hiperparâmetros lado a lado.
- Incluir um script de linha de comando para reproduzir um experimento comparando CNN simples vs. ResNet em um mesmo *seed*.

---

## Licença

Repositório de uso educacional e portfólio pessoal. Ainda não possui arquivo `LICENSE` formal.
