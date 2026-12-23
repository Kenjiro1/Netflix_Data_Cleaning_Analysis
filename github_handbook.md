# Git Handbook
## Guia prático de comandos Git

Este handbook reúne os principais comandos do Git para
versionamento de código, gerenciamento de branches e
integração com repositórios remotos, como o GitHub.

---

# 1. Configuração inicial

| Comando | Descrição |
|---|---|
| `git --version` | Verifica a versão instalada do Git. |
| `git config --global user.name "Seu Nome"` | Configura o nome do usuário. |
| `git config --global user.email "seu@email.com"` | Configura o e-mail do usuário. |
| `git config --list` | Exibe as configurações do Git. |

# 2. Criando e clonando repositórios

| Comando | Descrição |
|---|---|
| `git init` | Inicializa um repositório Git na pasta atual. |
| `git clone <url>` | Clona um repositório remoto. |
| `git remote -v` | Lista os repositórios remotos configurados. |
| `git remote add origin <url>` | Adiciona um repositório remoto chamado origin. |

### Exemplo

```bash
git init
git remote add origin https://github.com/usuario/projeto.git
```

---

# 3. Verificando alterações

| Comando | Descrição |
|---|---|
| `git status` | Mostra o estado atual dos arquivos. |
| `git diff` | Mostra alterações ainda não adicionadas ao staging. |
| `git diff --staged` | Mostra alterações adicionadas ao staging. |
| `git log` | Exibe o histórico de commits. |
| `git log --oneline` | Exibe o histórico resumido. |

---

# 4. Adicionando arquivos e criando commits

| Comando | Descrição |
|---|---|
| `git add arquivo.py` | Adiciona um arquivo ao staging. |
| `git add .` | Adiciona alterações da pasta atual e subpastas ao staging. |
| `git commit -m "mensagem"` | Cria um commit com as alterações preparadas. |
| `git commit --amend` | Permite alterar o último commit. |

### Exemplo

```bash
git status

git add main.py

git commit -m "feat: adiciona análise exploratória"
```

### Padrões de mensagens de commit

| Prefixo | Utilização |
|---|---|
| `feat:` | Nova funcionalidade. |
| `fix:` | Correção de erro. |
| `docs:` | Alterações na documentação. |
| `refactor:` | Refatoração do código. |
| `test:` | Adição ou alteração de testes. |
| `chore:` | Tarefas de manutenção. |

---

# 5. Trabalhando com branches

Branches permitem desenvolver funcionalidades sem alterar
diretamente a branch principal.

| Comando | Descrição |
|---|---|
| `git branch` | Lista branches locais. |
| `git branch -a` | Lista branches locais e remotas conhecidas. |
| `git branch nome` | Cria uma branch. |
| `git switch nome` | Alterna para uma branch existente. |
| `git switch -c nome` | Cria e acessa uma nova branch. |
| `git branch -d nome` | Exclui uma branch local já integrada. |
| `git merge nome` | Integra a branch indicada à branch atual. |

### Exemplo

```bash
git switch -c feature/analise-netflix

git add .

git commit -m "feat: adiciona análise dos dados"

git switch main

git merge feature/analise-netflix
```

---

# 6. Trabalhando com GitHub

| Comando | Descrição |
|---|---|
| `git push` | Envia commits para a branch remota configurada. |
| `git push -u origin main` | Envia a branch main e configura o upstream. |
| `git pull` | Busca e integra alterações do remoto. |
| `git fetch` | Busca atualizações sem integrá-las automaticamente. |
| `git remote -v` | Exibe os endereços dos repositórios remotos. |

### Exemplo

```bash
git add .

git commit -m "docs: atualiza documentação"

git push origin main
```

---

# 7. Desfazendo alterações

> Atenção: alguns comandos podem descartar alterações.
> Verifique o estado do repositório antes de executá-los.

| Comando | Descrição |
|---|---|
| `git restore arquivo.py` | Descarta alterações não preparadas no arquivo. |
| `git restore --staged arquivo.py` | Remove o arquivo do staging sem descartar suas alterações. |
| `git revert <hash>` | Cria um novo commit que desfaz um commit anterior. |
| `git reset --soft HEAD~1` | Remove o último commit, mantendo suas alterações no staging. |
| `git reset --hard HEAD~1` | Remove o último commit e descarta as alterações correspondentes. |

### Exemplo: remover arquivo do staging

```bash
git restore --staged main.py
```

### Exemplo: desfazer um commit publicado

```bash
git revert abc1234
```

---

# 8. Utilizando git stash

O stash permite guardar temporariamente alterações
sem precisar criar um commit.

| Comando | Descrição |
|---|---|
| `git stash` | Guarda alterações rastreadas temporariamente. |
| `git stash -u` | Guarda alterações, incluindo arquivos não rastreados. |
| `git stash list` | Lista os stashes existentes. |
| `git stash pop` | Reaplica o stash mais recente e o remove se a aplicação for bem-sucedida. |
| `git stash apply` | Reaplica o stash sem removê-lo. |
| `git stash drop` | Remove o stash mais recente. |

### Exemplo

```bash
git stash

git switch main

git stash pop
```

---

# 9. Utilizando .gitignore

O arquivo `.gitignore` permite definir arquivos e pastas
que não devem ser rastreados pelo Git.

### Exemplo para projetos Python e Machine Learning

```gitignore
# Ambientes virtuais
.venv/
venv/
env/

# Arquivos temporários Python
__pycache__/
*.py*

* Variáveis de ambiente*.env
.env.*

# Jupyter Notebook
.ipynb_checkpoints/

# Modelos treinados
*.pkl
*.*oblib
*.h5

# Bases de dados locais*data/raw/
*.sqlite3*
# Configurações locais*.vscode/
```

>*Importante: o `.gitignore` não rem*ve automaticamente
> arquivos que *á estão sendo rastreados pelo*Git.

Para interromper o rastreame*to*de um arquivo*
mantendo sua*cópia local:

```bash
git rm --cac*ed arquivo
*``

---

# 10. Resolvendo conflito**de merge

Confl*tos podem ocorrer quando duas bran*hes modificam
as mesmas partes de *m arquivo.

### Procedimento

1.*Execute*o*merge.
2. Identifique os arquivos *om conflito.
3* Abra os arquivos e resolva as dif*renças*
4. Adicione os arquivos corrigido* ao staging.
5. Finalize o merge.
*### Exemplo

```bash**it merge feature/model*

git*status

git add main.py

git commi*
```

Para cancelar um merge*em andamento:

```bash
git merge*--abort
```

---

# 11. Fluxo de t*abalho recomendado*
### Iniciando o*trabalho

```bash
git switch main
*git pull*origin main

git switch -c feature*nova*funcionalidade
```

### Durante o *esenvolvimento

```bash
git status*
git add .

git commit*-m "feat: implementa nova funciona*idade"
*``

### Publicando a*branch

```bash
git push -u origin*feature/nova*funcionalidade
```

Após*a revisão e*integração da branch no Git*ub,
atualize a branch principal:

*``bash
*it switch main

git pull origin ma*n
```

---

# 12. Comandos mais*utilizados

| Comando | Finalidade*|
|---|---|
| `git status` | Verif*car alterações. |
| `git add .` |*Preparar alterações para commit. |*| `git commit -m "mensagem"` | Reg*strar alterações* |
| `git push` | Enviar commits.*|
| `git pull` | Atual*zar a branch local. |
|*`git branch` | List*r branches. |
| `git switch -* nome` | Criar e acessar uma branc*. |
| `git merge*nome` | Integr*r alterações. |
| `git log --on*line` | Consultar histórico. |
| `*it*stash` | Guardar alterações tempor*riamente.*|

---

# 13. Boas práticas

1* Crie commits pequenos e com mensa*ens des*ritivas.
2. Utilize*branches para desenvolver novas fu*cionalidades.
3* Evite enviar senhas, tokens e*arquivos `.env`.
4. Utilize `.giti*nore` para arquivos tempor*rios e locais*
5. Execute `git*status` antes de criar commits.
6.*Atual*ze sua branch*antes de*iniciar*novas alterações.
7. Evite utiliza* `git*push --force` em*branches compartilhadas.
8. Não ut*lize `*it reset --hard` sem compreender*suas consequências.
9. Document* o projeto utilizando*um arquivo `README.md*.
10. Para datasets*e modelos grandes* considere utilizar Git L*S ou armazenamento*externo.

---

# 14. Refer*ncias

- [Documentação oficial do *it](https://git*s*m.com/docs)
- *Livro Pro Git](https://git-scm.com*book/en/v*)
- [Documentação do GitHub](https*//*ocs.github.com/)
````*