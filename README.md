# mini_transformer
.
## Fontes dos dados

### Corpus de texto

O modelo é treinado sobre a **Wikipedia em português**, obtida pelo dataset
[`wikimedia/wikipedia`](https://huggingface.co/datasets/wikimedia/wikipedia),
hospedado no Hugging Face.

- **Versão utilizada:** `20231101.pt` (dump de 1º de novembro de 2023)
- **Mantenedor:** Wikimedia Foundation
- **Licença:** o texto da Wikipedia é distribuído sob
  [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) e GFDL.
  Os artigos pertencem aos seus respectivos autores, e o uso exige atribuição.

### Preparação dos dados

O notebook [`prep_base.ipynb`](prep_base.ipynb) faz todo o pré-processamento:

1. Carrega a Wikipedia em português via *streaming*, embaralhando com seed fixa (`1337`) para garantir reprodutibilidade.
2. Descarta artigos com menos de 500 caracteres.
3. Separa 500 artigos para validação; o restante é usado no treino.
4. Treina um tokenizador **Byte-Level BPE** com vocabulário de 16.000 tokens.
5. Converte os artigos em IDs de tokens (separados por `<eos>`) e salva em formato NumPy (`.npy`).
6. Publica os arquivos gerados (`tokenizer.json`, `val_ids.npy`, `new_train_ids.npy`) em um repositório de dataset no Hugging Face.

> **Nota:** o notebook usa `kaggle_secrets` para ler o token do Hugging Face,
> portanto foi projetado para rodar no Kaggle. Para executá-lo em outro
> ambiente, substitua essa parte pela sua própria forma de autenticação.

Os arquivos gerados (`.npy` e `tokenizer.json`) não estão versionados neste repositório.
