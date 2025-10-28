## 🕓 Resumo Cronológico do Desenvolvimento

Abaixo está um resumo das principais fases do desenvolvimento, organizado de forma cronológica com base nos commits realizados no repositório.

---

### 🧩 Configuração inicial
- Preparação do ambiente, estrutura base do projeto e ficheiros principais.

---

### 🔐 Autenticação e gestão de utilizadores
Inclui a criação e integração do sistema de login, registo, verificação de email e recuperação de palavra-passe.
- Integração com **Supabase Auth** para gestão de sessões.
- Registo de novos utilizadores.
- Recuperação de senha e atualização de perfil.
- Verificação de email e melhorias de segurança.

---

### 🛒 Compras e carrinho
Desenvolvimento do fluxo completo de compras:
- Implementação do módulo de carrinho com persistência.
- Integração de notificações de confirmação por email.
- Melhoria do feedback visual e integração com menu principal.

---

### 📦 Gestão de produtos
- Criação e listagem de produtos.  
- Funções auxiliares (`produtos_utils.py`) para manipulação e estatísticas.  

---

### 💬 Sistema de comentários
- Implementação de comentários por produto.  
- Julgamento e aprovação de comentários por administradores.  
- Correções de bugs e ajustes de permissões.  
- Ligação ao sistema de login para associar comentários ao utilizador autenticado.

---

### ✉️ Notificações e comunicação
- Envio de email de confirmação de compra.  
- Integração de mensagens automáticas no fluxo de checkout.

---

### 🧹 Correções e melhorias
- Diversos **refactors**, **bug fixes** e merges entre ramos.  
- Melhoria de feedback ao utilizador e da lógica de autenticação.  
- Organização do menu principal e consistência entre módulos.