# Fórmulas

> **Data:** 10 de dezembro de 2026

As fórmulas do Excel permitem realizar cálculos e automatizar operações dentro das planilhas, facilitando o trabalho com dados e valores.

---

## Operações matemáticas

Para inserir uma fórmula, selecione a célula desejada e comece sempre pelo sinal de igual (`=`), seguido do cálculo que deseja realizar.

Diferentemente da matemática convencional, no Excel o sinal de igual deve aparecer antes da operação.

**Principais operações:**

| Operação | Exemplo | Resultado |
|---|---|---:|
| Soma | `=5+5` | 10 |
| Subtração | `=10-2` | 8 |
| Multiplicação | `=3*5` | 15 |
| Divisão | `=6/2` | 3 |

Também é possível realizar cálculos com números decimais, como `=5,5/2`, cujo resultado será 2,75.

---

## Utilizando fórmulas em tabelas

Em uma tabela de controle de estoque, podemos utilizar fórmulas para calcular automaticamente o preço total de cada produto.

Por exemplo, considerando as colunas **Quantidade**, **Preço Unitário** e **Preço Total**, basta multiplicar a quantidade pelo preço unitário.

Uma maneira de fazer isso seria inserir diretamente os números:

`=5*50`

Entretanto, existe um problema: se algum desses valores for alterado na tabela, o resultado não será atualizado, pois a fórmula utiliza números fixos.

### Utilizando referências de células

Para resolver esse problema, podemos utilizar as referências das células em vez de digitar os números diretamente.

Por exemplo:

`=B3*C3`

Nesse caso, o Excel multiplica o conteúdo da célula B3 pelo conteúdo da célula C3.

Assim, quando um dos valores utilizados na fórmula for alterado, o resultado será atualizado automaticamente.

**Dica:** não é necessário digitar manualmente o nome das células. Durante a criação da fórmula, também podemos clicar diretamente nas células desejadas para adicioná-las ao cálculo.
