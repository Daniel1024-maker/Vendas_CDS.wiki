*Listar CD*

Sumário: O usuário usa o sistema para verificar as informações de um CD.

Ator Principal: Funcionário da loja.

Ator Secundário: Sistema da loja.

Precondições: O usuário deve estar logado no sistema.

Fluxo Principal:

1. O Funcionário acessa a opção de Listar através do sistema.
2. O sistema apresenta uma tela para o funcionário informar o nome ou código(id) do produto
3. O funcionário é levado a uma tela onde o sistema irá mostrar as informações do produto informado.

Fluxo de Exceção:(2) Falha ao localizar o produto(CD)

1. O sistema falha ao realizar a pesquisa do código ou nome do produto(CD).
2. O sistema avisa que não conseguiu achar o produto(CD) e retorna a tela inicial de Listar.

Fluxo Alternativo:(2) Mais de um produto(CD) com o mesmo nome informado

1. O sistema mostra ao funcionário todos os produtos com o mesmo nome.
2. O funcionário escolhe uma das opções de produtos(CDs) apresentado pelo sistema.
3. O funcionário é levado a uma tela onde o sistema irá mostrar as informações do produto selecionado.