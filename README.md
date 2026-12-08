# Igreja Presbiteriana Unida Coreana de São Paulo (Igreja Yonhap)

Bem-vindo à organização oficial do ministério de Tecnologia e Comunicação (**YPCom Tech**) da **Igreja Yonhap** (`igrejayonhap.com.br`).

Este espaço reúne as iniciativas de desenvolvimento, automação e soluções digitais construídas por nossa equipe de voluntários para apoiar a comunicação, a gestão e os ministérios da igreja.

---

## ⛪ Quem Somos

Somos uma comunidade cristã reformada localizada no Bom Retiro, em São Paulo (SP), com cultos e ministérios bilíngues (Coreano e Português). O ministério **YPCom Tech** atua na retaguarda tecnológica da igreja, desenvolvendo ferramentas que reduzem o trabalho manual e facilitam o serviço dos demais ministérios.

- **Site Oficial:** [www.igrejayonhap.com.br](https://www.igrejayonhap.com.br)
- **Endereço:** Rua Solon, 1018 — Bom Retiro, São Paulo - SP
- **Contato Técnico:** `tecnologia@igrejayonhap.com.br`

---

## 🔀 Fluxo de Trabalho (Git Flow)

Para manter a estabilidade dos projetos em produção e facilitar a colaboração entre os voluntários, adotamos o seguinte fluxo:

### 1. Estrutura de Branches
- **`main`:** Branch de produção (protegida). Não aceita *push* direto.
- **`feat/<nome-da-feature>`:** Para novas funcionalidades ou automações (ex: `feat/notificacao-telegram`).
- **`fix/<nome-do-ajuste>`:** Para correções de bugs ou ajustes pontuais (ex: `fix/margem-pdf`).
- **`docs/<nome-da-doc>`:** Para atualizações de documentação (ex: `docs/atualiza-readme`).

### 2. Passo a Passo para Contribuir
1. **Sincronize a `main` local** antes de iniciar qualquer tarefa:
   ```bash
   git checkout main
   git pull origin main
   ```
2. **Crie sua branch de trabalho** a partir da `main`:
   ```bash
   git checkout -b feat/minha-alteracao
   ```
3. **Desenvolva e valide localmente**, seguindo os padrões definidos no `README.md` de cada repositório.
4. **Envie a branch e abra um Pull Request (PR):**
   ```bash
   git push -u origin feat/minha-alteracao
   ```
5. **Revisão e Merge:** Abra o PR no GitHub descrevendo o que foi alterado e marque outro membro da equipe para revisão antes de realizar o merge na `main`.

---

## 🔒 Boas Práticas & Segurança

- **Segredos e Credenciais:** Nunca faça commit de arquivos `.env`, tokens de API, senhas ou chaves JSON. Utilize sempre os arquivos `.env.example` como referência e os cofres/gerenciadores de segredos oficiais da equipe.
- **Documentação:** Toda nova variável de ambiente ou dependência adicionada deve ser documentada no `README.md` do respectivo projeto.
