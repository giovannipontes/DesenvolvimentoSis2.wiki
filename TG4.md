# TG4 - Modelagem de Interação e Aplicação de Padrões GRASP

## 1. Introdução

Neste documento, será apresentada a modelagem de interação do sistema ERP Simplificado, com base no caso de uso crítico "Registrar Venda", previamente definido no TG1. Utilizaremos o Diagrama de Sequência UML para representar o fluxo de mensagens entre os objetos, além de aplicar os padrões GRASP como fundamentos do design orientado a objetos.

---

## 2. Caso de Uso: Registrar Venda

### Fluxo Principal:
1. O Vendedor acessa o sistema e inicia o registro de venda.
2. O sistema solicita os dados do cliente e dos produtos.
3. O Vendedor informa os dados.
4. O sistema calcula o valor total da venda.
5. O Vendedor confirma a transação.
6. O sistema registra a venda e disponibiliza a emissão da nota fiscal.

---

## 3. Diagrama de Sequência UML
![Screenshot 2025-05-19 170303](https://github.com/user-attachments/assets/b0884f3d-b17b-4c9e-bced-1e1b76020f18)



**Objetos envolvidos:**
- `:Vendedor` (ator)
- `TelaVenda` (interface de usuário)
- `ControleVenda` (controlador do caso de uso)
- `Venda` (entidade de negócio)
- `Produto`, `Cliente` (entidades associadas)
- `RepositorioVenda`, `RepositorioProduto`, `RepositorioCliente` (persistência)

---

## 4. Aplicação dos Padrões GRASP

| Padrão GRASP     | Aplicação no Diagrama                                  | Justificativa                                                                 |
|------------------|--------------------------------------------------------|-------------------------------------------------------------------------------|
| **Controlador**  | `ControleVenda` coordena as interações da venda        | Centraliza as regras do caso de uso e coordena as entidades envolvidas       |
| **Criador**      | `ControleVenda` cria a instância de `Venda`            | É quem inicia o processo e tem os dados necessários para instanciar a venda  |
| **Especialista** | `Venda` calcula o valor total                          | A entidade `Venda` possui os dados necessários para calcular o total         |
| **Baixo Acoplamento** | `TelaVenda` apenas envia comandos para o controlador | Evita lógica de negócio em camadas de interface                              |
| **Alta Coesão**  | Cada classe tem responsabilidade única e clara         | Facilita manutenção, leitura e reutilização                                  |

---

## 5. Conclusão

A modelagem de interação com base no caso de uso "Registrar Venda" permitiu visualizar claramente as responsabilidades e interações entre os objetos envolvidos. A utilização dos padrões GRASP garantiu um design orientado a objetos mais robusto, com responsabilidades bem definidas, promovendo baixo acoplamento e alta coesão entre os componentes do sistema.