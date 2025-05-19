# TG3 - Levantamento e Especificação de Requisitos

## Histórico de Revisões

| Versão | Data       | Descrição                                                                      | Autor    |
|--------|------------|--------------------------------------------------------------------------------|----------|
| 1.1    | 01/02/2024 | TG1 - Cenário de negócio, concepção do sistema e modelo de caso de uso         | Equipe   |
| 1.2    | 10/03/2024 | TG2 - Modelagem de negócio e prototipação                                       | Equipe   |
| 1.3    | 29/03/2024 | TG3 - Levantamento e especificação de requisitos                               | Equipe   |

---

# Especificação de Requisitos do Sistema ERP

## Introdução

Este documento é o repositório de todos os requisitos do sistema ERP para gerenciamento de produtos, clientes e vendas. Ele abrange os requisitos derivados dos casos de uso, além das especificações de segurança, usabilidade, confiabilidade, desempenho e regras de negócio.

---

## Requisitos Funcionais

- **RF01 - Gerenciar Produtos**  
  - O sistema deve permitir ao Administrador cadastrar, editar e excluir produtos no estoque.

- **RF02 - Gerenciar Clientes**  
  - O sistema deve permitir ao Administrador cadastrar e atualizar informações dos clientes.

- **RF03 - Registrar Vendas**  
  - O sistema deve permitir ao Vendedor registrar uma venda, selecionar produtos e associar a um cliente.

- **RF04 - Emitir Nota Fiscal**  
  - Após a finalização da venda, o sistema deve gerar automaticamente a nota fiscal em formato digital.

- **RF05 - Gerar Relatórios de Vendas**  
  - O sistema deve permitir ao Gestor gerar relatórios financeiros com filtros por período e produto.

- **RF06 - Calcular Total da Venda**  
  - O sistema deve calcular o valor total da venda com base na quantidade e preço dos produtos.

- **RF07 - Cadastro de Novo Cliente Durante Venda**  
  - O sistema deve permitir que o Vendedor cadastre um novo cliente no momento da venda, caso necessário.

- **RF08 - Verificação de Estoque**  
  - O sistema deve validar se os produtos informados estão disponíveis em estoque antes de concluir a venda.

---

## Requisitos Não Funcionais

### Segurança

- **RNF01 - Autenticação de Acesso**  
  - O sistema deve exigir autenticação por login e senha para acesso.

- **RNF02 - Perfis de Usuário**  
  - Cada tipo de usuário (administrador, vendedor, gestor) deve ter permissões específicas no sistema.

- **RNF03 - Backup de Dados**  
  - O sistema deve realizar backups automáticos diariamente para garantir integridade dos dados.

### Usabilidade

- **RNF04 - Interface Responsiva**  
  - A interface do sistema deve ser compatível com computadores e tablets utilizados na empresa.

- **RNF05 - Feedback Visual e Sonoro**  
  - O sistema deve exibir alertas visuais e emitir sons para confirmar ações críticas (ex: venda concluída, erro de estoque).

### Confiabilidade

- **RNF06 - Continuidade de Operação em Falha**  
  - Em caso de falha de conexão com o servidor fiscal, o sistema deve permitir continuar a venda e emitir nota posteriormente.

### Desempenho

- **RNF07 - Tempo de Resposta**  
  - O sistema deve responder a ações do usuário em no máximo 2 segundos na maioria das funcionalidades.

---

## Regras de Negócio

- **RBN01 - Limite de Desconto**  
  - O sistema deve permitir aplicar descontos de até 20%. Valores acima exigem autorização de um gestor.

- **RBN02 - Estoque Insuficiente**  
  - O sistema deve impedir a conclusão da venda se não houver estoque disponível para os produtos selecionados.

- **RBN03 - Cadastro Obrigatório de Cliente**  
  - Toda venda deve estar associada a um cliente previamente cadastrado ou registrado no momento da venda.
