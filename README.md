# DESAFIO QA BEEDOO 2025 - Analista de Qualidade

Este repositório contém os entregáveis para o desafio de Analista de Qualidade de Software Júnior da Beedoo.

**Candidato(a):** Daniel Augusto Zago

---

## 1. Links dos Entregáveis

* **Documentação de Casos de Teste (Google Sheets):** https://docs.google.com/spreadsheets/d/1j4-PwYXTPIgcmnZ0RzGM2kxG9_ZC-0kroaMMQxmdXDI/edit?usp=sharing
* **Evidências de Teste em MP4 (Google Drive):** https://drive.google.com/drive/folders/1-UHcq8ED0i3gtIGoLtjqI2emDzSxZRrQ?usp=sharing

---

## 2. User Story (História de Usuário)

> **Como um:** Gerente de Conteúdo da plataforma Beedoo,
> **Eu quero:** Cadastrar, visualizar e excluir cursos do catálogo,
> **Para que:** Eu possa manter a oferta de cursos sempre atualizada para os usuários.

### Critérios de Aceite (ACs)

* **AC 01:** O gerente deve poder cadastrar um curso "On-line" preenchendo todos os seus campos (Nome, Descrição, Instrutor, URL da Imagem, Datas, Vagas, Link de Inscrição).
* **AC 02:** O gerente deve poder cadastrar um curso "Presencial" preenchendo todos os seus campos (substituindo "Link" por "Endereço").
* **AC 03:** Ao cadastrar um curso com sucesso, ele deve ser exibido corretamente na "Lista de cursos".
* **AC 04:** O gerente deve poder excluir um curso da lista clicando em "EXCLUIR CURSO".
* **AC 05 [Validação]:** O sistema NÃO deve permitir o cadastro de um curso sem os campos obrigatórios (Nome, Datas, Vagas, Tipo de curso).
* **AC 06 [Validação]:** O sistema NÃO deve permitir o cadastro de "Número de vagas" com valor negativo.
* **AC 07 [Validação]:** O sistema NÃO deve permitir o cadastro de um curso com a "Data de fim" anterior à "Data de início".
* **AC 08 [Validação]:** O sistema NÃO deve permitir o cadastro de datas inválidas (ex: 31/02/2026).
* **AC 09 [Validação]:** O sistema NÃO deve permitir o cadastro de um curso "On-line" sem "Link de inscrição" ou "Presencial" sem "Endereço".
* **AC 10 [Segurança]:** O sistema deve tratar (sanitizar) entradas de texto para prevenir ataques de XSS (Cross-Site Scripting).

---

## 3. Documentação: Decisões Tomadas para a User Story

Para a criação desta User Story e seus Critérios de Aceite (ACs), foram tomadas as seguintes decisões estratégicas, focadas na mentalidade de Qualidade:

1.  **Definição da Persona:** Foi escolhido o "Gerente de Conteúdo" como o ator. Esta persona representa o usuário administrativo que tem a responsabilidade de gerenciar o catálogo, o que se alinha perfeitamente com as funcionalidades de "Cadastrar", "Listar" (Visualizar) e "Excluir".

2.  **Escopo da Funcionalidade:** A história cobre o ciclo de vida básico do curso (Criar, Ler e Deletar). A funcionalidade de "Editar" (Update) não foi incluída, pois não está presente nas telas fornecidas.

3.  **Critérios de Aceite Focados em Validação:** Os Critérios de Aceite foram escritos intencionalmente não apenas para cobrir o "caminho feliz" (AC 01-04), mas para definir *explicitamente* as regras de negócio e validações (AC 05-09). Ao criar ACs para regras de negócio (como vagas negativas ou datas invertidas), nós transformamos requisitos implícitos em requisitos testáveis. Isso foi fundamental para identificar a maioria dos bugs encontrados, pois tínhamos uma "fonte da verdade" clara para comparar o comportamento esperado vs. o atual.

4.  **Critério de Aceite de Segurança (AC 10):** Foi incluído um AC focado em segurança (XSS) para demonstrar uma mentalidade de "testar para quebrar" (test-to-break). Isso garante que requisitos não-funcionais, mas críticos, sejam validados, alinhando-se aos "Pontos de Atenção" do desafio.

---

## 4. Relatório de Bugs

| ID | Título | Gravidade | Prioridade | Passos para Reproduzir | Resultado Esperado | Resultado Atual |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **BUG-001** | **Falha na Exclusão:** O curso não é removido da lista. | **Crítica** | Alta | 1. Cadastrar um curso. <br> 2. Na lista, clicar em "EXCLUIR CURSO". | O curso deve ser removido da lista. | Um pop-up "curso excluído" aparece, mas o curso permanece na lista. (Ref. CT-004, CT-014) |
| **BUG-002** | **Cadastro de Curso com Campos Vazios.** | **Alta** | Alta | 1. Acessar "Cadastro de curso". <br> 2. Clicar em "CADASTRAR CURSO" sem preencher nada. | O sistema deve exibir mensagens de erro nos campos obrigatórios e não deve criar o curso. | O curso é cadastrado com sucesso e um "card fantasma" (vazio) aparece na lista. (Ref. CT-006) |
| **BUG-003** | **Validação de Campos Obrigatórios Incompleta.** | **Alta** | Alta | 1. Preencher *apenas* o "Nome do curso". <br> 2. Clicar em "CADASTRAR CURSO". | O sistema deve exibir erros nos outros campos obrigatórios (Datas, Vagas, Tipo, etc). | O curso é cadastrado com sucesso, faltando dados essenciais. (Ref. CT-007) |
| **BUG-004** | **Validação de Vagas Negativas Inexistente.** | **Alta** | Média | 1. Preencher os campos. <br> 2. No campo "Número de vagas", inserir "-10". <br> 3. Clicar em "CADASTRAR CURSO". | O sistema deve exibir um erro "Número de vagas não pode ser negativo". | O curso é cadastrado com sucesso e exibe "-10 VAGAS" na lista. (Ref. CT-008) |
| **BUG-005** | **Validação de Regra de Negócio (Dropdowns).** | **Alta** | Média | 1. Preencher os campos, mas deixar "Tipo de curso" como "Selecione...". <br> 2. Clicar em "CADASTRAR CURSO". | O sistema deve exibir um erro "Selecione um tipo de curso". | O curso é cadastrado com sucesso sem tipo definido. (Ref. CT-017) |
| **BUG-006** | **Erro 404 ao Recarregar Página (Erro de Rota).** | **Alta** | Média | 1. Acessar a página de cadastro. <br> 2. Preencher o formulário. <br> 3. Recarregar a página (F5 ou Cmd+R). | A página de cadastro deve ser recarregada, mantendo ou limpando os campos. | O site exibe um erro "Página não encontrada (404)" da Netlify. (Ref. CT-022) |
| **BUG-007** | **Validação de Datas Incorreta (Fim < Início).** | **Média** | Média | 1. Preencher "Data de início" com 10/10/2026. <br> 2. Preencher "Dados de fim" com 01/01/2026. | O sistema deve exibir um erro "Data de fim deve ser posterior à data de início". | O curso é cadastrado com sucesso. (Ref. CT-010) |
| **BUG-008** | **Validação de Data Inválida (31/02).** | **Média** | Média | 1. Preencher o campo "Data de início" com "31/02/2026". | O componente de data deve impedir a seleção ou exibir um erro de data inválida. | A data "31/02/2026" é aceita (mesmo sendo um dia que não existe). (Ref. CT-018) |
| **BUG-009** | **Validação de Campos Condicionais (Link/Endereço).** | **Média** | Média | 1. Selecionar "On-line" e deixar "Link de inscrição" vazio. <br> 2. Cadastrar. (Repetir para "Presencial" sem "Endereço"). | O sistema deve exigir o "Link" para "On-line" e o "Endereço" para "Presencial". | O curso é cadastrado com sucesso em ambos os casos. (Ref. CT-011, CT-012) |
| **BUG-010** | **Falha de Validação ao Colar (Paste) em Campo Numérico.** | **Média** | Média | 1. Copiar um texto que contenha hífens e números (ex: um link de URL). <br> 2. Ir ao formulário de cadastro. <br> 3. Colar (Ctrl+V) o texto no campo "Número de vagas". | O campo deve aceitar *apenas* os números ou bloquear a colagem inteiramente. | O campo aceita caracteres inválidos (como hífens `-`) junto com os números. (Ref. CT-024) |
| **BUG-011** | **Formulário Não é Limpo Após Cadastro (Usabilidade).** | **Baixa** | Baixa | 1. Preencher e cadastrar um curso com sucesso. <br> 2. Observar o formulário. | O formulário deve ser limpo para permitir o cadastro de um novo curso. | O formulário permanece preenchido com os dados do curso anterior. (Ref. CT-023) |
| **BUG-012** | **Validação Fraca de Formato de URL.** | **Baixa** | Baixa | 1. Selecionar "On-line". <br> 2. Inserir "www" ou "meusite" no campo "Link de inscrição". | O sistema deve exigir um formato de URL válido (ex: `http://` ou `https://`). | O curso é cadastrado com sucesso. (Ref. CT-016) |
| **BUG-013** | **Ausência de Limite de Caracteres (Risco de Layout).** | **Baixa** | Baixa | 1. Inserir 1000 caracteres no "Nome" e "Descrição". <br> 2. Cadastrar o curso. | Os campos devem ter um limite (ex: `maxlength`) ou o card na lista deve tratar o texto (ex: "...") | O sistema aceita o texto. (Isso pode quebrar o layout da lista). (Ref. CT-019) |
