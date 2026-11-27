# Explorador-Interativo-de-Batch-Effect-com-PCA-3D

# Explorador Interativo de Batch Effect com PCA 3D

Ferramenta educacional, executada 100% no navegador, que mostra em 3D como o **efeito de lote (batch effect)** distorce dados de expressão gênica e como a correção muda o resultado.

[![DOI](https://zenodo.org/badge/DOI/[SEU-DOI].svg)](https://doi.org/[SEU-DOI])
[![Licença: MIT](https://img.shields.io/badge/licença-MIT-green.svg)](LICENSE)

**Demonstração:** [link da demo]

## Por que isso importa

Diferenças técnicas entre lotes (dia do experimento, reagente, operador, plataforma) podem ser maiores que a diferença biológica real. Se não forem percebidas, a análise agrupa as amostras pelo lote e não pela condição. Visualizar o problema é o primeiro passo antes de qualquer correção.

## O que a ferramenta faz

- PCA em 3D interativo (rotacionar, dar zoom, colorir por lote ou por condição)
- Upload de CSV com seus próprios dados
- Transformação log2(x+1)
- Correção de lote por centralização do gene dentro de cada lote
- Agrupamento por k-means e métrica de pureza
- Dados sintéticos de exemplo já incluídos

## Como usar

1. Baixe ou clone o repositório.
2. Abra `explorador-3d-v2.html` no navegador. Não precisa instalar nada.

### Formato do CSV

[descreva aqui: genes nas linhas ou nas colunas, onde ficam as colunas de lote e condição, com um exemplo de 3 linhas]

## Arquivos

| Arquivo | Descrição |
|---|---|
| `explorador-3d-v2.html` | Versão completa |
| `explorador-3d-batch.html` | Primeira versão |
| `simulador-mutacoes.html` | Simulador DNA → códons → proteína |

## Como funciona

O PCA foi implementado do zero em JavaScript, sem bibliotecas de análise. A correção de lote usa centralização por gene dentro de cada lote, que é um método simples e didático, **não equivalente** a métodos como ComBat ou Harmony.

## Limitações

- Os dados padrão são sintéticos.
- A correção usada é simplificada e serve para fins educacionais.
- Não substitui pipelines validados de análise de expressão gênica.

## Próximos passos

- [ ] Testar com dataset público do NCBI GEO
- [ ] Adicionar UMAP e t-SNE
- [ ] Reescrever a análise em Python (scikit-learn/scanpy)
- [ ] Comparar com ComBat e Harmony

## Transparência

Este projeto foi desenvolvido com auxílio de IA (Claude) e estudado, revisado e adaptado por mim.

## Como citar

> Oliveira, T. A. (2026). *Explorador Interativo de Batch Effect com PCA 3D* (v1.0.0). Zenodo. https://doi.org/[SEU-DOI]

## Licença

[MIT](LICENSE) © 2026 Taciane de Almeida Oliveira

## Autora

**Taciane de Almeida Oliveira**, estudante de Biomedicina com foco em bioinformática.
[Portfólio](https://taci.bio) · [GitHub](https://github.com/[seu-usuario]) · [LinkedIn]([seu-link])
