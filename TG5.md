# TG5 - Visão de Componentes do Sistema ERP

## 1. Introdução

Neste artefato, apresentamos a visão de alto nível do sistema ERP Simplificado utilizando o diagrama de componentes. A representação mostra como os principais módulos se organizam e interagem entre si, proporcionando uma visão clara da estrutura de software do sistema.

---

## 2. Diagrama de Componentes

![Screenshot 2025-05-26 110239](https://github.com/user-attachments/assets/87e14eff-1723-4201-9b97-288d1123c086)




---

## 3. Descrição dos Componentes

| Componente         | Função                                                                 |
|--------------------|------------------------------------------------------------------------|
| **InterfaceWeb**   | Responsável por receber as interações do usuário com o sistema         |
| **ControladorERP** | Coordena a lógica de negócio, encaminhando ações para os módulos       |
| **ModuloProdutos** | Executa operações de cadastro, edição e consulta de produtos           |
| **ModuloClientes** | Responsável pelo gerenciamento de dados dos clientes                   |
| **ModuloVendas**   | Registra vendas, calcula totais e aciona o serviço de nota fiscal      |
| **ServicoNotaFiscal** | Gera e emite as notas fiscais digitais após uma venda ser concluída |
| **BancoDeDados**   | Armazena os dados persistentes de produtos, clientes e vendas          |

---

## 4. Justificativa das Conexões

- A `InterfaceWeb` comunica-se com o `ControladorERP` ao receber ações dos usuários.
- O `ControladorERP` delega operações para os módulos específicos: `ModuloProdutos`, `ModuloClientes` e `ModuloVendas`.
- O `ModuloVendas`, após concluir uma venda, aciona o `ServicoNotaFiscal` para emissão da nota.
- Todos os módulos realizam operações de leitura e escrita no `BancoDeDados`, garantindo persistência das informações.

---

## 5. Conclusão

O diagrama de componentes evidencia a separação de responsabilidades dentro do sistema ERP, promovendo modularidade, reutilização e manutenibilidade. Cada componente tem um papel bem definido e se comunica com os demais por meio de conexões lógicas coesas.
