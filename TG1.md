# TG1 - Cenário de Negócio, Concepção do Sistema e Modelo de Caso de Uso

## 1. Cenário de Negócio / Concepção

### Problema ou Oportunidade Percebida  
Atualmente, empresas enfrentam dificuldades na gestão eficiente de produtos, clientes e vendas. O uso de planilhas ou sistemas fragmentados gera inconsistência de dados, retrabalho e falhas operacionais.

### Razão ou Justificativa para esta Demanda  
A implementação de um sistema ERP simplificado possibilitará a centralização e automatização das informações, reduzindo erros manuais, melhorando a tomada de decisão e aumentando a produtividade da empresa.

## 2. Descrição Sucinta do Produto de Software

O sistema ERP será composto por três módulos principais:

- **Gestão de Produtos**: Cadastro, edição e exclusão de produtos no estoque.  
- **Gestão de Clientes**: Registro e atualização de informações de clientes.  
- **Gestão de Vendas**: Registro de vendas, emissão de notas fiscais e geração de relatórios financeiros.

## 3. Clientes, Usuários e Demais Envolvidos/Impactados

- **Clientes**: Pequenas e médias empresas que precisam de um sistema ERP simplificado.  
- **Usuários**: Funcionários administrativos, vendedores e gestores da empresa.  
- **Demais Impactados**: Contadores e fornecedores que interagem com os processos de vendas e estoques.

## 4. Principais Critérios de Qualidade para o Produto

- **Usabilidade**: Interface intuitiva e de fácil navegação.  
- **Segurança**: Controle de acesso baseado em perfis de usuário.  
- **Disponibilidade**: Garantia de funcionamento com alta confiabilidade.  
- **Escalabilidade**: Capacidade de crescimento conforme a demanda da empresa.

## 5. Casos de Uso

### 5.1 Identificação dos Casos de Uso por Ator

| Ator         | Caso de Uso              |
|--------------|--------------------------|
| Administrador| Gerenciar produtos       |
| Administrador| Gerenciar clientes       |
| Vendedor     | Registrar vendas         |
| Vendedor     | Emitir nota fiscal       |
| Gestor       | Gerar relatórios de vendas|

### 5.2 Casos de Uso Resumidos

#### Caso de Uso: Gerenciar Produtos
- **Ator**: Administrador  
- **Fluxo**:  
  - Ator acessa o módulo de produtos.  
  - Sistema exibe a lista de produtos cadastrados.  
  - Ator pode adicionar, editar ou excluir um produto.  
  - Sistema salva as alterações e atualiza a lista.

#### Caso de Uso: Gerenciar Clientes
- **Ator**: Administrador  
- **Fluxo**:  
  - Ator acessa o módulo de clientes.  
  - Sistema exibe a lista de clientes.  
  - Ator cadastra ou atualiza os dados de um cliente.  
  - Sistema valida os dados e salva.

#### Caso de Uso: Registrar Vendas
- **Ator**: Vendedor  
- **Fluxo**:  
  - Ator acessa o módulo de vendas.  
  - Sistema solicita dados do cliente e dos produtos.  
  - Ator insere os dados.  
  - Sistema calcula o valor total.  
  - Ator confirma a venda.  
  - Sistema registra e oferece emissão de nota fiscal.

#### Caso de Uso: Emitir Nota Fiscal
- **Ator**: Vendedor  
- **Fluxo**:  
  - Ator acessa o histórico de vendas.  
  - Sistema apresenta a opção de gerar nota fiscal.  
  - Ator confirma.  
  - Sistema gera a nota fiscal em formato PDF.

#### Caso de Uso: Gerar Relatórios de Vendas
- **Ator**: Gestor  
- **Fluxo**:  
  - Ator acessa o painel de relatórios.  
  - Sistema exibe filtros de data e produto.  
  - Ator seleciona os filtros desejados.  
  - Sistema gera o relatório.

### 5.3 Caso de Uso Crítico: Registrar Vendas

- **Nome**: Registrar Vendas  
- **Ator Primário**: Vendedor  
- **Resumo**: Este caso permite ao vendedor registrar uma nova venda no sistema, associando cliente e produtos.

#### Fluxo Principal:
1. O vendedor acessa o sistema e seleciona "Registrar Venda".
2. O sistema solicita os dados do cliente e os produtos vendidos.
3. O vendedor informa os produtos e respectivas quantidades.
4. O sistema calcula o valor total da venda.
5. O vendedor confirma a transação.
6. O sistema registra a venda e disponibiliza a opção de emissão da nota fiscal.

#### Fluxos Alternativos:
- **Cliente não cadastrado**:
  - O vendedor clica em “Cadastrar Cliente”.
  - O sistema exibe o formulário de cadastro.
  - O cliente é cadastrado e retornamos ao passo 2 do fluxo principal.
  
- **Produto sem estoque**:
  - O sistema alerta o vendedor.
  - O vendedor pode remover ou substituir o item antes de prosseguir.

#### Pré-condições:
- O vendedor está autenticado no sistema.
- Existem produtos cadastrados.

#### Pós-condições:
- A venda é registrada no sistema.
- A nota fiscal pode ser emitida.

## 6. Diagrama de Caso de Uso

>

![tg1image](https://github.com/user-attachments/assets/6f464b71-434e-41d8-810a-2634003cc22d)

