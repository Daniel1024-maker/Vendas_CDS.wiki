**Aluga um CD(s)**

Sumário: Funcionário usa o sistema para alugar CD(s)

Ator Principal: Funcionário

Ator Secundário: Sistema, Cliente

Precondições: Funcionário estra logado no sistema

Fluxo Principal
1. O funcionário acessa a opção alugar através do sistema
2. O sistema pede para escrever o id ou nome do CD
3. O funcionário digita um deles
4. O sistema pede para escrever a data atual, a quantidade de dias e a forma de pagamento
5. O funcionário informa o sistema sobre esses dados.
6. O sistema retorna a data de devolução e o caso de uso termina

Fluxo de Exceção: (2) Nome ou id não encontrado
1. O sistema não consegue achar esse produto
2. O sistema informa o funcionário e o caso de uso encerra