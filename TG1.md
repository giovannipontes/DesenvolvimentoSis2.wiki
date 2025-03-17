

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TG1 - Cenário de Negócio, Concepção do Sistema e Modelo de Caso de Uso</h1>
<h2>Cenário de Negócio / Concepção</h2>
<h3>Problema ou Oportunidade Percebida</h3>
<p>Atualmente, empresas enfrentam dificuldades na gestão eficiente de produtos, clientes e vendas. O uso de planilhas ou sistemas fragmentados gera inconsistência de dados, retrabalho e falhas operacionais.</p>
<h3>Razão ou Justificativa para esta Demanda</h3>
<p>A implementação de um sistema ERP simplificado possibilitará a centralização e automatização das informações, reduzindo erros manuais, melhorando a tomada de decisão e aumentando a produtividade da empresa.</p>
<h3>Descrição Sucinta do Produto de Software</h3>
<p>O sistema ERP será composto por três módulos principais:</p>
<ul>
<li><strong>Gestão de Produtos</strong>: Cadastro, edição e exclusão de produtos no estoque.</li>
<li><strong>Gestão de Clientes</strong>: Registro e atualização de informações de clientes.</li>
<li><strong>Gestão de Vendas</strong>: Registro de vendas, emissão de notas fiscais e relatórios financeiros.</li>
</ul>
<h3>Clientes, Usuários e Demais Envolvidos/Impactados</h3>
<ul>
<li><strong>Clientes</strong>: Pequenas e médias empresas que precisam de um sistema ERP simplificado.</li>
<li><strong>Usuários</strong>: Funcionários administrativos, vendedores e gestores da empresa.</li>
<li><strong>Demais Impactados</strong>: Contadores e fornecedores que interagem com os processos de vendas e estoques.</li>
</ul>
<h3>Principais Critérios de Qualidade para o Produto</h3>
<ul>
<li><strong>Usabilidade</strong>: Interface intuitiva e de fácil navegação.</li>
<li><strong>Segurança</strong>: Controle de acesso baseado em perfis de usuário.</li>
<li><strong>Disponibilidade</strong>: Garantia de funcionamento com alta confiabilidade.</li>
<li><strong>Escalabilidade</strong>: Capacidade de crescimento conforme a demanda da empresa.</li>
</ul>
<h2>Modelo de Caso de Uso</h2>
<h3>Identificação dos Casos de Uso por Ator</h3>

Ator | Caso de Uso
-- | --
Administrador | Gerenciar produtos
Administrador | Gerenciar clientes
Vendedor | Registrar vendas
Vendedor | Emitir nota fiscal
Gestor | Gerar relatórios de vendas


<h3>Descrição Resumida dos Casos de Uso</h3>
<ul>
<li><strong>Gerenciar produtos</strong>: O administrador pode adicionar, editar e excluir produtos.</li>
<li><strong>Gerenciar clientes</strong>: O administrador pode cadastrar e atualizar informações de clientes.</li>
<li><strong>Registrar vendas</strong>: O vendedor pode registrar uma venda e associá-la a um cliente.</li>
<li><strong>Emitir nota fiscal</strong>: O sistema gera uma nota fiscal após o registro da venda.</li>
<li><strong>Gerar relatórios de vendas</strong>: O gestor pode visualizar relatórios detalhados das vendas realizadas.</li>
</ul>
<h3>Caso de Uso Crítico: Registrar Vendas</h3>
<h4>Descrição Completa</h4>
<p><strong>Nome</strong>: Registrar Vendas<br>
<strong>Ator Primário</strong>: Vendedor<br>
<strong>Fluxo Principal</strong>:</p>
<ol>
<li>O vendedor acessa o sistema e seleciona a opção "Registrar Venda".</li>
<li>O sistema solicita os dados do cliente e os produtos vendidos.</li>
<li>O vendedor informa os produtos e suas respectivas quantidades.</li>
<li>O sistema calcula o valor total da venda.</li>
<li>O vendedor confirma a transação.</li>
<li>O sistema registra a venda e disponibiliza a opção de emissão da nota fiscal.</li>
</ol>
<p><strong>Fluxo Alternativo</strong>:</p>
<ul>
<li>Se o cliente não estiver cadastrado, o vendedor pode cadastrá-lo antes de continuar a venda.</li>
<li>Se um produto estiver sem estoque, o sistema alerta o vendedor para ajustar a venda.</li>
</ul>
<h3>Diagrama de Caso de Uso</h3>
<p></p></body></html><!--EndFragment-->
</body>
</html>

![TG1 drawio](https://github.com/user-attachments/assets/f66ddcad-0167-4912-bb4b-07d013d94078)


