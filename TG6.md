# TG6 - Arquitetura do Sistema com Diagrama de Pacotes

## 1. Introdução

Nesta etapa do projeto, apresentamos a arquitetura do sistema ERP Simplificado por meio de um Diagrama de Pacotes UML. A arquitetura escolhida como base é a **Arquitetura em Camadas**, por se adequar ao escopo e complexidade do sistema, promovendo separação de responsabilidades, manutenibilidade e escalabilidade.

---

## 2. Arquitetura em Camadas

A arquitetura em camadas organiza o sistema em níveis bem definidos, onde cada camada tem uma função específica e depende apenas da camada inferior. Para este projeto, utilizamos as seguintes camadas:

| Camada           | Responsabilidade principal                                       |
|------------------|------------------------------------------------------------------|
| **Apresentação** | Interface com o usuário (UI), telas de cadastro, venda, relatórios |
| **Aplicação**    | Controla o fluxo de dados e regras de interação                  |
| **Domínio**      | Define as entidades principais e suas regras de negócio          |
| **Infraestrutura** | Gerencia acesso a dados, serviços externos e persistência       |

---

## 3. Diagrama de Pacotes UML

> 
![tg6](https://github.com/user-attachments/assets/475ad010-df8e-4ac4-b57a-0dbbc37b724e)


**Pacotes utilizados:**
- `ui`: Componentes de interface com o usuário (Ex: TelaVenda, TelaProduto)
- `controller`: Fluxo do sistema, orquestra ações entre UI e domínio
- `model`: Contém as classes principais como Produto, Cliente, Venda
- `repository`: Responsável por persistência das entidades
- `service`: Serviços auxiliares (ex: emissão de nota fiscal)
- `database`: Representa o sistema de banco de dados

---

## 4. Justificativa das Dependências

- `ui` depende de `controller`, pois todas as ações partem da interface.
- `controller` depende de `model` e `repository`, pois coordena a lógica.
- `repository` se comunica com `database`, realizando persistência.
- `service` é acessado por `controller` ou `model`, quando necessário.
- Cada camada depende **apenas da camada abaixo**, garantindo baixo acoplamento.

---

## 5. Conclusão

A adoção da arquitetura em camadas permite que o sistema ERP Simplificado seja facilmente mantido, testado e expandido. O diagrama de pacotes evidencia a separação de responsabilidades e a organização lógica do projeto, cumprindo os princípios da boa engenharia de software.