# FORMULÁRIO DE TESTE DE SOFTWARE

## Projeto: Ordenação QuickSort e Busca Binária

---

# 1. Identificação do Projeto

- **Nome do Projeto:** Sistema de Ordenação e Busca de Dados
- **Algoritmos Utilizados:** QuickSort e Busca Binária
- **Versão:** 1.0
- **Responsável:** Leandro Santos
- **Data:** 21/05/2026

---

# 2. Objetivo do Teste

Verificar o funcionamento correto dos algoritmos QuickSort e Busca Binária, garantindo que:

- os elementos sejam ordenados corretamente;
- a busca encontre os valores existentes;
- o sistema informe quando o valor não existir;
- o programa funcione sem erros.

---

# 3. Descrição do Sistema

O sistema permite:

1. Inserir números em um vetor;
2. Ordenar os dados utilizando o algoritmo QuickSort;
3. Realizar buscas utilizando Busca Binária;
4. Exibir os resultados encontrados.

---

# 4. Casos de Teste

| ID | Funcionalidade | Entrada | Resultado Esperado | Resultado Obtido | Status |
|----|----------------|----------|-------------------|------------------|--------|
| CT-01 | Ordenação QuickSort | 5, 2, 9, 1, 7 | Vetor ordenado: 1,2,5,7,9 | Funcionou corretamente | ✅ Aprovado |
| CT-02 | Busca Binária valor existente | Buscar número 7 | Sistema encontra o número | Número encontrado | ✅ Aprovado |
| CT-03 | Busca Binária valor inexistente | Buscar número 10 | Sistema informa não encontrado | Mensagem exibida corretamente | ✅ Aprovado |
| CT-04 | Vetor vazio | Nenhum elemento | Sistema não deve apresentar erro | Funcionou corretamente | ✅ Aprovado |
| CT-05 | Elementos repetidos | 4,4,2,2,1 | Ordenação correta com repetições | Funcionou corretamente | ✅ Aprovado |

---

# 5. Ambiente de Teste

- **Linguagem:** PHP
- **IDE:** Visual Studio Code
- **Sistema Operacional:** Windows 10
- **Hardware:** Computador padrão acadêmico

---

# 6. Metodologia Utilizada

Foram realizados testes funcionais para validar:

- ordenação correta dos elementos;
- desempenho da busca;
- tratamento de erros;
- funcionamento em diferentes cenários.

---

# 7. Resultados Obtidos

Os algoritmos apresentaram funcionamento correto durante os testes realizados.

O QuickSort demonstrou alta eficiência na ordenação dos dados e a Busca Binária encontrou rapidamente os elementos desejados em vetores ordenados.

---

# 8. Conclusão

Os testes realizados demonstraram que o sistema atende aos requisitos propostos.

O algoritmo QuickSort apresentou boa performance na organização dos dados, enquanto a Busca Binária mostrou eficiência na localização de elementos específicos.

O projeto pode ser utilizado para fins acadêmicos e estudos de estruturas de dados e algoritmos.

---

# 9. Referências

- Introduction to Algorithms
- Estruturas de Dados e Algoritmos em Java
- Documentação Java Oficial
- Documentação C++ Reference