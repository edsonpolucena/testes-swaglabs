**ID do Caso de Teste:** CT001  
**Descrição:** Validar login com credenciais válidas no site Swag Labs

**Pré-condições:**
- Navegador aberto
- Acesso ao site https://www.saucedemo.com/
- Usuário "standard_user" cadastrado

**Etapas:**
1. Acessar a URL do sistema
2. Preencher o campo "Username" com "standard_user"
3. Preencher o campo "Password" com "secret_sauce"
4. Clicar no botão "Login"

**Resultados Esperados:**
- O sistema deve redirecionar o usuário para a página de produtos (/inventory.html)

**Resultado do Teste:**
✅ Aprovado — usuário foi redirecionado corretamente

**Pós-condições:**
- Usuário permanece logado
- Ambiente pronto para execução de testes de navegação

---
---

**ID do Caso de Teste:** CT002 
**Descrição:** Exibir mensagem e bloquear sessão quando o usuário está “locked”

**Pré-condições:**
- Navegador aberto
- Acesso ao site https://www.saucedemo.com/
- Usuário "locked_out_user" bloqueado no backend

**Etapas:**
1. Acessar a URL do sistema
2. Preencher o campo "Username" com "locked_out_user"
3. Preencher o campo "Password" com "secret_sauce"
4. Clicar no botão "Login"

**Resultados Esperados:**
- Mensagem de erro: Sorry, this user has been locked out.

**Resultado do Teste:**
✅ Aprovado — Mensagem de erro exibida corretamente

**Pós-condições:**
- Conta permanece bloqueada (status inalterado).
- Nenhuma sessão ativa; storage/cookies limpos.
---
---

**ID do Caso de Teste:** CT003 
**Descrição:** Login com usuário com problema

**Pré-condições:**
- Navegador aberto
- Acesso ao site https://www.saucedemo.com/
- Usuário "problem_user"

**Etapas:**
1. Acessar a URL do sistema
2. Preencher o campo "Username" com "problem_user"
3. Preencher o campo "Password" com "secret_sauce"
4. Clicar no botão "Login"

**Resultados Esperados:**
- Login bem-sucedido, mas com falhas visuais ou funcionais.

**Resultado do Teste:**
✅ Aprovado — Login realizado com sucesso, mas foram observadas falhas visuais ou comportamentais conforme esperado para o perfil de teste.

**Pós-condições:**
- Usuário logado no sistema
- Página de produtos exibida com possíveis bugs (ex: imagens quebradas, botões desalinhados)- 
---
---
**ID do Caso de Teste:** CT004
**Descrição:** Login com problema de performace

**Pré-condições:**
- Navegador aberto
- Acesso ao site https://www.saucedemo.com/
- Usuário "performance_glitch_user"

**Etapas:**
1. Acessar a URL do sistema
2. Preencher o campo "Username" com "performance_glitch_user"
3. Preencher o campo "Password" com "secret_sauce"
4. Clicar no botão "Login"

**Resultados Esperados:**
- Login bem-sucedido, mas com problema de performace.

**Resultado do Teste:**
✅ Aprovado — Login realizado com sucesso, mas demora na resposta, conforme esperado para o perfil de teste.

**Pós-condições:**
- Usuário logado no sistema
- Página de produtos exibida. 
---
---
# Casos de Teste — Login

---

### **ID do Caso de Teste:** CT005  
**Descrição:** Login com usuário com erro

**Pré-condições:**
- Navegador aberto  
- Acesso ao site https://www.saucedemo.com/  
- Usuário "error_user" disponível para testes

**Etapas:**
1. Acessar a URL do sistema  
2. Preencher o campo "Username" com "error_user"  
3. Preencher o campo "Password" com "secret_sauce"  
4. Clicar no botão "Login"

**Resultados Esperados:**
- Comportamento inesperado ou erro interno no sistema

**Resultado do Teste:**
✅ Aprovado — Erro foi reproduzido conforme esperado para o perfil de teste

**Pós-condições:**
- Nenhuma sessão ativa  
- Sistema permanece instável ou com falha visível

---

### **ID do Caso de Teste:** CT006  
**Descrição:** Login com usuário visual

**Pré-condições:**
- Navegador aberto  
- Acesso ao site https://www.saucedemo.com/  
- Usuário "visual_user" disponível para testes

**Etapas:**
1. Acessar a URL do sistema  
2. Preencher o campo "Username" com "visual_user"  
3. Preencher o campo "Password" com "secret_sauce"  
4. Clicar no botão "Login"

**Resultados Esperados:**
- Login bem-sucedido com problemas visuais (ex: layout quebrado, imagens fora do lugar)

**Resultado do Teste:**
✅ Aprovado — Layout apresentou falhas visuais conforme esperado

**Pós-condições:**
- Usuário logado  
- Página de produtos exibida com problemas de renderização

---

### **ID do Caso de Teste:** CT007  
**Descrição:** Login com usuário inválido

**Pré-condições:**
- Navegador aberto  
- Acesso ao site https://www.saucedemo.com/

**Etapas:**
1. Acessar a URL do sistema  
2. Preencher o campo "Username" com "usuario_invalido"  
3. Preencher o campo "Password" com "secret_sauce"  
4. Clicar no botão "Login"

**Resultados Esperados:**
- Exibição de mensagem de erro: Username and password do not match any user in this service.

**Resultado do Teste:**
✅ Aprovado — Mensagem de erro exibida corretamente

**Pós-condições:**
- Nenhuma sessão ativa  
- Sistema permanece na tela de login

---

### **ID do Caso de Teste:** CT008  
**Descrição:** Login com senha incorreta

**Pré-condições:**
- Navegador aberto  
- Acesso ao site https://www.saucedemo.com/  
- Usuário "standard_user" disponível para testes

**Etapas:**
1. Acessar a URL do sistema  
2. Preencher o campo "Username" com "standard_user"  
3. Preencher o campo "Password" com "senha_errada"  
4. Clicar no botão "Login"

**Resultados Esperados:**
- Exibição de mensagem de erro: Username and password do not match any user in this service. 

**Resultado do Teste:**
✅ Aprovado — Mensagem de erro exibida corretamente

**Pós-condições:**
- Nenhuma sessão ativa  
- Sistema permanece na tela de login

---

### **ID do Caso de Teste:** CT009  
**Descrição:** Login com campos vazios

**Pré-condições:**
- Navegador aberto  
- Acesso ao site https://www.saucedemo.com/

**Etapas:**
1. Acessar a URL do sistema  
2. Deixar os campos "Username" e "Password" em branco  
3. Clicar no botão "Login"

**Resultados Esperados:**
- Exibição de mensagem de erro: Username is required.

**Resultado do Teste:**
✅ Aprovado — Mensagem de erro exibida corretamente

**Pós-condições:**
- Nenhuma sessão ativa  
- Sistema permanece na tela de login
