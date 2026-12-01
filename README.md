# CN 2026 — Cálculo Numérico

Repositório da disciplina de **Cálculo Numérico** (2026), de [grazielealmeidadosanjos](https://github.com/grazielealmeidadosanjos).

Aqui ficam reunidas as atividades da disciplina: notebooks em Python feitos no Google Colab, listas de exercícios, animações, um pôster e trabalhos escritos. A ordem abaixo segue o andamento do curso.

## Conteúdo

### Introdução a Python

| Arquivo | Descrição |
| --- | --- |
| `Stencil comandos básicos em python` | Roteiro com os comandos básicos de Python usados na disciplina |

### Erros e aritmética computacional

| Arquivo | Descrição |
| --- | --- |
| `atividade1.código.ipynb` | Código da Atividade I |
| `atividade1.gif` | Animação da Atividade I |
| `atividade1.pôster` | Pôster da Atividade I |
| `atividade2.ipynb` | Atividade II: **overflow** |
| `atividade3.ipynb` | Atividade III |

### Sistemas lineares

| Arquivo | Descrição |
| --- | --- |
| `atividade4animação.codigo.ipynb` | Código da animação da **eliminação de Gauss** |
| `atividade4animação.gif` | Animação da eliminação de Gauss |
| `atividade5.lista.ipynb` | I Lista de Exercícios |
| `atividade6codigo.ipynb` | Atividade de **sistemas lineares** |
| `atividade6.lista.pdf` | Lista de exercícios da atividade 6 |
| `atividade7.ipynb` | Atividade do método de **Gauss-Seidel** |

### Interpolação polinomial

| Arquivo | Descrição |
| --- | --- |
| `atividade8.ipynb` | Atividade do **polinômio de Lagrange** |
| `Atividade_Explanatoria_Interpolacao_Polinomia...` | Atividade explanatória sobre interpolação polinomial e o **erro de interpolação** |

### Literatura Matemática

| Arquivo | Descrição |
| --- | --- |
| `Literatura_Matemática.pdf` | Trabalho sobre a filosofia da matemática em poemas e livros clássicos (Pessoa e Millay) |

## Principais assuntos

1. **Overflow** e limites da aritmética de computador
2. **Eliminação de Gauss**, com animação do passo a passo
3. **Sistemas lineares**: métodos diretos e o método iterativo de **Gauss-Seidel**
4. **Interpolação polinomial**: polinômio de **Lagrange** e erro de interpolação

## Como usar

1. Clone o repositório:

   ```bash
   git clone https://github.com/grazielealmeidadosanjos/cn2026.git
   cd cn2026
   ```

2. Abra os notebooks no [Google Colab](https://colab.research.google.com) (menu *Arquivo > Abrir notebook > GitHub*) ou localmente com Jupyter:

   ```bash
   pip install jupyter numpy matplotlib
   jupyter notebook
   ```

3. Execute as células em ordem. Os GIFs são gerados pelos códigos das atividades 1 e 4.

## Observações

- Os códigos têm fins **didáticos**, feitos para acompanhar as aulas.
- Cada atividade pode depender de bibliotecas como `numpy` e `matplotlib`; se der erro de importação, instale com `pip`.

## Autora

**Graziele Almeida dos Anjos** — [@grazielealmeidadosanjos](https://github.com/grazielealmeidadosanjos)
