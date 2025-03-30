# Histórico de Revisões

| Versão | Data       | Descrição                                                                      | Autor    |
|--------|------------|--------------------------------------------------------------------------------|----------|
| 1.1    | 01/02/2024 |TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso      | Equipe |
| 1.2    | 10/03/2024 |TG2 - Modelagem de negócio e prototipação | Equipe   |
| 1.3    | 29/03/2024 |TG3 - Levantamento e especificação de requisitos  | Equipe |



# Especificação de Requisitos do Sistema ERP

## Introdução
Este documento é o repositório de todos os requisitos do sistema ERP para gerenciamento de produtos, clientes e vendas. Ele abrange os requisitos não documentados nos casos de uso, além das especificações de segurança, usabilidade, confiabilidade, desempenho e regras de negócio.

## Requisitos Funcionais

- **RF01 - Cadastro de Produtos**
  - Descrição: O sistema deve permitir ao Administrador cadastrar, editar e excluir produtos.
  - Detalhes: O Administrador pode incluir informações como nome, descrição, preço e quantidade em estoque.
  - Fonte: Caso de uso "Gerenciar Produtos"

- **RF02 - Registro de Vendas**
  - Descrição: O sistema deve permitir que o Vendedor registre uma venda e emita a nota fiscal.
  - Detalhes: O Vendedor seleciona os produtos vendidos e o sistema calcula o total da venda automaticamente.
  - Fonte: Caso de uso "Registrar Vendas"

## Requisitos Não Funcionais

### Segurança
- **RNF01 - Autenticação de Usuário**: Toda utilização requer autenticação do usuário.
- **RNF02 - Troca de Senha**: Mensalmente, os usuários devem realizar a alteração da senha de acesso ao sistema.
- **RNF03 - Autenticação Dupla**: Para usuários da gerência, a autenticação deve ser realizada utilizando duplo fator de verificação.

### Usabilidade
- **RNF04 - Visibilidade do Texto**: O cliente será capaz de ver o que está escrito em um grande monitor de vídeo do ponto de venda. O texto deve ser facilmente visível a uma distância de um metro.
- **RNF05 - Daltonismo**: Cores associadas com formas comuns de daltonismo devem ser evitadas.
- **RNF06 - Alertas Sonoros**: O caixa frequentemente está olhando para o cliente ou para os itens que ele está comprando. Portanto, sinais e alertas devem ser informados por sons, em vez de somente por meios visuais.

### Confiabilidade
- **RNF07 - Recuperação de Falhas**: Se ocorrer uma falha no uso de um serviço externo (autorização de pagamentos, sistema de contabilidade, etc.), tente resolver o problema com uma solução local, como armazenar os dados e seguir em frente, para completar uma venda.

### Desempenho
- **RNF08 - Tempo de Autorização de Pagamento**: O sistema deve ser capaz de obter autorização externa de pagamento em menos de 1 minuto, em 90% das vezes.

## Regras de Negócio

- **RBN01 - Limite de Desconto**: O sistema deve permitir um desconto máximo de 20% em cada venda. Caso o vendedor tente aplicar um desconto maior, o sistema deve gerar um alerta.
- **RBN02 - Verificação de Estoque**: O sistema não deve permitir o registro de vendas para produtos que estão sem estoque. Caso o produto esteja esgotado, o sistema deve exibir uma mensagem de erro.

