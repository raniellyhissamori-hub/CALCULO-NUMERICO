# Cálculo Numérico — Algoritmos, Aproximações e Literatura Matemática

> "A matemática pura é, à sua maneira, a poesia das ideias lógicas; o cálculo numérico é a arte de traduzir essa poesia para o mundo finito das máquinas."

Este repositório reúne as atividades práticas, simulações e demonstrações desenvolvidas na disciplina de **Cálculo Numérico**. O objetivo central é explorar como problemas matemáticos contínuos são discretizados e resolvidos computacionalmente com controle de erro e eficiência algorítmica.

---

## Literatura Matemática: A Arquitetura Oculta dos Sistemas Lineares

Quando observamos fenômenos físicos, redes elétricas, estruturas de engenharia ou modelos econômicos, raramente encontramos variáveis isoladas. Tudo está interligado em teias de dependências mútuas que, na linguagem da matemática, assumem a forma de um sistema linear:

$$A\mathbf{x} = \mathbf{b}$$

Nesta expressão concisa habita um universo de possibilidades. A matriz **A** representa a estrutura do sistema — as conexões e restrições impostas pela realidade. O vetor **b** carrega as forças externas ou condições de contorno. E o vetor **x** é o mistério que buscamos desvendar: o estado de equilíbrio onde todas as equações se harmonizam simultaneamente.

### O Caminho Direto: A Elegância da Eliminação de Gauss

Para sistemas de pequeno e médio porte, **Carl Friedrich Gauss** nos legou um método de elegância cirúrgica. A **Eliminação de Gauss** não altera a essência geométrica do problema; ela apenas muda a perspectiva pela qual o observamos.

Por meio de operações elementares sobre linhas — escalonamento e combinações lineares — transformamos um emaranhado denso de equações em uma **matriz triangular superior** (**U**). Nesse novo formato, o sistema se revela em cascata: a última variável surge isolada, e por **substituição retroativa**, cada incógnita subsequente desvenda a anterior, como peças de dominó caindo em perfeita ordem.

Contudo, no universo finito dos computadores, a aritmética de ponto flutuante cobra seu preço. Divisões por números próximos de zero amplificam erros de arredondamento, exigindo estratégias como o **pivoteamento parcial** para preservar a estabilidade numérica da solução.

### A Dança da Convergência: O Método de Gauss-Seidel

Quando os sistemas crescem para milhares ou milhões de equações — como ocorre na simulação de fluidos ou na análise de elementos finitos —, os métodos diretos tornam-se computacionalmente exaustivos e consomem memória excessiva. É nesse cenário que abandonamos a busca pela solução exata em um único golpe e abraçamos a filosofia da **aproximação sucessiva**.

O **Método de Gauss-Seidel** transforma a resolução algébrica em um processo dinâmico de refinamento. Partindo de um chute inicial **x⁽⁰⁾**, cada componente **xᵢ** é recalculada isoladamente utilizando os valores mais recentes já obtidos naquela mesma iteração:

$$x_i^{(k+1)} = \frac{1}{a_{ii}} \left( b_i - \sum_{j=1}^{i-1} a_{ij}x_j^{(k+1)} - \sum_{j=i+1}^{n} a_{ij}x_j^{(k)} \right)$$

A cada ciclo, o erro residual diminui e o vetor aproximado orbita cada vez mais perto da solução verdadeira, até que a diferença entre duas iterações consecutivas seja menor que uma tolerância **ε** pré-estabelecida. Quando a matriz **A** possui **diagonal estritamente dominante**, essa convergência deixa de ser uma aposta e torna-se uma garantia matemática.

---

## Índice de Atividades Entregues

| # | Atividade | Tema Principal | Formato / Acesso |
| :-: | :--- | :--- | :--- |
| **01** | **Atividade 1** | Fundamentos de Cálculo Numérico | [Notebook (.ipynb)](https://github.com/raniellyhissamori-hub/CALCULO-NUMERICO/blob/main/atividade1Cnana.ipynb) |
| **02** | **Atividade 2** | Métodos Numéricos e Implementação | [Notebook (.ipynb)](https://github.com/raniellyhissamori-hub/CALCULO-NUMERICO/blob/main/calculo_numerico_atv2ana.ipynb) |
| **03** | **Atividade 3** | Desenvolvimento Analítico e Notação | [Documento Mathcha](https://www.mathcha.io/editor/EllPVIpwI5gIGqhEeVrvOuDJXyvziyr8pwjtLZMZWB) |
| **04** | **Atividade 4** | Animação da Eliminação de Gauss | [Notebook (.ipynb)](https://github.com/raniellyhissamori-hub/CALCULO-NUMERICO/blob/main/Anima%C3%A7%C3%A3o_da_Elimina%C3%A7%C3%A3o_de_Gauss.ipynb) |
| **05** | **Atividade 5** | Resolução de Sistemas Lineares | [Notebook (.ipynb)](https://github.com/raniellyhissamori-hub/CALCULO-NUMERICO/blob/main/Atividade_5.ipynb) |
| **06** | **Atividade 6** | Método Iterativo de Gauss-Seidel | [Google Colab](https://colab.research.google.com/drive/1wfmPCRHZubKEeRMF1EPZhhYHwITXe_Ee?authuser=0#scrollTo=CsXBkKJwHq_X) |
| **07** | **Tarefa Extra** | Interpolação Polinomial e Análise de Erros | [Notebook (.ipynb)](https://github.com/raniellyhissamori-hub/CALCULO-NUMERICO/blob/main/Tarefa_Interpolacao_Erros_Ranielly.ipynb) |

---

## Tecnologias Utilizadas

* **Python 3** — Linguagem base para implementação dos algoritmos.
* **NumPy & SciPy** — Manipulação matricial e operações de álgebra linear.
* **Matplotlib** — Visualização gráfica, análise de convergência e animações.
* **Jupyter Notebook / Google Colab** — Ambiente interativo de documentação e execução.
