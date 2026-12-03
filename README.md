# Cálculo Numérico

Atividades da disciplina. O código está em notebooks para o Google Colab e os relatórios em PDF. Os arquivos permanecem na raiz do repositório: os notebooks trazem um botão do Colab que aponta para esses endereços.

## Qual arquivo é qual atividade

| Arquivo | Atividade | Formato |
| --- | --- | --- |
| [atividade_tipos_de_erro.ipynb](atividade_tipos_de_erro.ipynb) | Tipos de erro | Notebook |
| [atividade_2_estabilidade.ipynb](atividade_2_estabilidade.ipynb) | Atividade 2 — estabilidade numérica | Notebook |
| [atividade_3.mathcha](atividade_3.mathcha) | Atividade 3 | Mathcha |
| [stencil_python.pdf](stencil_python.pdf) | Material de apoio | PDF |
| [atividade_5_gauss.ipynb](atividade_5_gauss.ipynb) | Atividade 5 — eliminação de Gauss | Notebook |
| [lista_gauss_seidel.ipynb](lista_gauss_seidel.ipynb) | Lista — método de Gauss–Seidel (código) | Notebook |
| [lista_gauss_seidel.pdf](lista_gauss_seidel.pdf) | Lista — método de Gauss–Seidel (entrega) | PDF |
| [tarefa_interpolacao_erros.ipynb](tarefa_interpolacao_erros.ipynb) | Interpolação e erros | Notebook |

## O que cada atividade faz

### Tipos de erro

Compara arredondamento e truncamento. Calcula erro absoluto, erro relativo e erro percentual em números soltos e numa série de medições de pressão, e mostra o efeito dessas cortes na média e no desvio padrão. Em seguida acompanha a vazão de um escoamento em tubo, em que o raio entra elevado à quarta potência: um erro pequeno no raio aparece ampliado na vazão. No fim, reduz o raio até a conta sumir no erro de representação do computador.

### Atividade 2 — estabilidade numérica

Simula a difusão da velocidade de um fluido entre duas placas, uma móvel e uma parada. O esquema explícito só permanece estável quando \(r = \nu \Delta t / \Delta y^2 \le 1/2\). A atividade calcula esse limite, compara um passo estável com um passo instável, observa a velocidade crescer além do valor físico e o programa estourar a faixa de números representáveis. Trocar `float32` por `float64` só atrasa essa falha. Refinar a malha aperta o passo de tempo permitido. Com um passo dentro do novo limite, o perfil se aproxima da reta do regime estacionário.

### Atividade 3

O arquivo `atividade_3.mathcha` é um documento do editor Mathcha. O conteúdo gravado nele é o modelo de demonstração do programa, com fórmulas de exemplo, e não a resolução de um exercício da disciplina.

### Material de apoio

`stencil_python.pdf` é uma folha de consulta. Reúne leitura de dados, laços, funções de `math`, criação de vetores e matrizes no NumPy, produto, determinante, inversa, `numpy.linalg.solve` e o início dos gráficos do Matplotlib. Não é uma atividade resolvida.

### Atividade 5 — eliminação de Gauss

Escreve sistemas lineares na forma \(Ax = b\) e na matriz aumentada. Resolve um sistema à mão pela eliminação de Gauss, sem troca de linhas, até a matriz triangular e a substituição regressiva. Classifica sistemas com infinitas soluções, nenhuma solução ou solução única. Implementa a eliminação em Python, compara o resultado com `numpy.linalg.solve` e aplica o método a um balanço de temperaturas.

### Lista — Gauss–Seidel

Resolve o sistema

\[
\begin{cases}
10x - y + 2z = 6, \\
-x + 11y - z = 22, \\
2x - y + 10z = -10
\end{cases}
\]

a partir de \((0,0,0)\), parando quando a maior diferença entre duas iterações fica abaixo de \(10^{-5}\). O notebook faz a iteração, a tabela e os gráficos do erro. O PDF junta a parte escrita à mão com o código, a tabela, os gráficos e o link deste repositório. A matriz é estritamente diagonal dominante, e a solução de referência é \((1, 2, -1)\).

### Interpolação e erros

Reconstrói a temperatura de uma barra de 6 m a partir de sensores, usando o perfil analítico só como referência. Compara o polinômio de Lagrange com splines linear, quadrática e cúbica, primeiro com dados exatos. Depois varia a quantidade de sensores e troca nós igualmente espaçados por nós de Chebyshev. Mede erro máximo, erro médio absoluto e RMSE, além do tempo de montar e de avaliar cada método. Com ruído de medição, mostra que aumentar o número de sensores equiespaçados no polinômio global amplifica o erro, e fecha com uma recomendação de qual método usar em cada caso.

## Minha literatura matemática

*O homem que calculava*, de Malba Tahan, pseudônimo de Júlio César de Mello e Souza, foi publicado em 1938. É um romance de viagem, não um manual. O narrador acompanha Beremiz Samir no caminho de Bagdá. Cada capítulo para numa disputa de herança, de pagamento ou de partilha, e a história só segue depois que a conta fecha.

A matemática entra como fala do personagem e como o que decide a cena. No episódio dos camelos, três irmãos herdam 35 animais. O testamento manda dar metade ao mais velho, um terço ao do meio e um nono ao mais novo. Essas frações somam \(17/18\), não o rebanho inteiro, e 35 não é divisível por 2, por 3 nem por 9. Beremiz junta o camelo em que viajava e passa a contar 36. A metade é 18, o terço é 12 e o nono é 4. A soma dá 34. Sobram dois: o que ele havia emprestado e mais um, que fica como pagamento. Cada irmão recebe um número inteiro de camelos e aceita a partilha. A conta não está num apêndice. Ela desfaz a briga e muda o que acontece em seguida. O restante do livro repete esse jeito: camelos, pães, moedas e pérolas carregam a operação, e o leitor acompanha a aritmética no meio da narrativa.
