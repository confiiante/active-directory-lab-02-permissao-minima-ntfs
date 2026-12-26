# File Server: Permissões NTFS e Grupos de Acesso por Setor

Laboratório 2 da minha trilha prática de estudos em **Analista de TI: Identidade, AD, GPO e M365**.

## Objetivo

Configurar permissões de acesso em pastas de diferentes setores, utilizando grupos para controlar os níveis de acesso dos usuários.

O laboratório tem como objetivo aplicar o princípio do menor privilégio por meio de grupos de segurança e permissões NTFS, utilizando o comando `icacls` para definir acessos de leitura e modificação. Também serão realizados testes de acesso efetivo e compartilhamento de diretórios pela rede utilizando o protocolo SMB e caminhos UNC.

## Arquitetura

![Arquitetura](prints/Arquitetura.png)

## O que foi realizado

1. Abri o PowerShell como administrador e verifiquei o ambiente de execução.
2. Criei a estrutura de pastas dos setores e adicionei arquivos para testes de acesso.
3. Criei grupos específicos para controlar as permissões de leitura e modificação.
4. Criei uma usuária fictícia para realizar os testes de acesso.
5. Adicionei a usuária ao grupo responsável pela permissão de leitura.
6. Apliquei as permissões NTFS nas pastas utilizando o comando `icacls`.
7. Verifiquei as permissões configuradas e validei o acesso efetivo da usuária de teste.
8. Configurei o compartilhamento da pasta utilizando SMB.
9. Testei o acesso ao diretório compartilhado por meio do caminho UNC.

## Estrutura de grupos e permissões

O laboratório utiliza grupos para centralizar o gerenciamento de acessos, evitando a necessidade de configurar permissões individualmente para cada usuário.

| Grupo | Finalidade |
|---|---|
| `GRP_Enfermagem_Leitura` | Permitir visualizar e consultar arquivos da pasta do setor. |
| `GRP_Enfermagem_Modificacao` | Permitir visualizar, criar, editar e excluir arquivos. |
| `GRP_Enfermagem_Admin` | Grupo destinado ao gerenciamento administrativo da pasta. |

### Tipos de permissões aplicadas

- **Leitura:** permite visualizar arquivos e consultar seu conteúdo, sem autorização para modificá-los.
- **Modificação:** permite visualizar, criar, editar e excluir arquivos e pastas.
- **Controle total:** permite administrar permissões e executar as demais operações sobre os arquivos e diretórios.

### Tecnologias e conceitos utilizados

- **Grupos de segurança:** organização dos usuários conforme suas permissões de acesso.
- **NTFS:** sistema de permissões utilizado para controlar o acesso aos arquivos e diretórios.
- **icacls:** ferramenta de linha de comando para consultar e configurar permissões NTFS.
- **SMB:** protocolo utilizado para disponibilizar pastas compartilhadas na rede.
- **UNC:** padrão de caminho utilizado para acessar compartilhamentos de rede, como `\\SERVIDOR\Enfermagem`.
- **Princípio do menor privilégio:** concessão somente das permissões necessárias para cada usuário executar suas atividades.

## Evidências do laboratório

Os prints abaixo demonstram a criação da estrutura de pastas, configuração dos grupos, aplicação das permissões NTFS e testes de acesso ao compartilhamento.

### 1. Estrutura de pastas dos setores

![Estrutura de pastas](prints/01-estrutura-pastas.png)

### 2. Grupos de permissão criados

![Grupos de permissão](prints/02-grupos-permissao.png)

### 3. Usuária de teste e associação ao grupo

![Usuária no grupo de leitura](prints/03-usuario-grupo-leitura.png)

## O que aprendi

- Como estruturar pastas de setores para organizar arquivos em um ambiente Windows.
- Como utilizar grupos para centralizar e facilitar o gerenciamento de permissões.
- Como aplicar permissões NTFS utilizando o comando `icacls`.
- A diferença entre permissões de leitura, modificação e controle total.
- Como validar o acesso de um usuário de acordo com os grupos aos quais pertence.
- Como funciona o princípio do menor privilégio na administração de arquivos.
- Como configurar compartilhamentos de pastas utilizando SMB.
- Como acessar diretórios compartilhados por meio de caminhos UNC.
- A importância de combinar corretamente as permissões de compartilhamento e NTFS para controlar o acesso aos arquivos.

## Área de conhecimento

**File Server e Gerenciamento de Permissões —** grupos de segurança, permissões NTFS, `icacls`, compartilhamento SMB, caminhos UNC, controle de acesso e princípio do menor privilégio.

## Limpeza e gerenciamento de recursos

O laboratório foi executado em ambiente local, sem utilização de serviços em nuvem ou recursos pagos.

Como limpeza, os recursos criados exclusivamente para os testes podem ser removidos após a validação e publicação do repositório.

Executar os comandos abaixo no PowerShell como administrador, substituindo os nomes caso sejam diferentes dos utilizados no laboratório:

```powershell
# Remover o compartilhamento SMB
Remove-SmbShare -Name "Enfermagem" -Force

# Remover a usuária de teste
Remove-LocalUser -Name "teste.enfermeira"

# Remover os grupos locais criados
Remove-LocalGroup -Name "GRP_Enfermagem_Leitura"
Remove-LocalGroup -Name "GRP_Enfermagem_Modificacao"
Remove-LocalGroup -Name "GRP_Enfermagem_Admin"

# Remover a estrutura de pastas do laboratório
Remove-Item -Path "C:\Labs\FileServer" -Recurse -Force
```

**Observação:** os comandos `Remove-LocalUser` e `Remove-LocalGroup` são destinados a contas e grupos locais do Windows. Caso os recursos tenham sido criados no Active Directory, a remoção deverá ser feita pelas ferramentas ou comandos correspondentes ao AD.

Os arquivos do laboratório podem ser mantidos no computador caso sejam utilizados como referência em estudos futuros.
