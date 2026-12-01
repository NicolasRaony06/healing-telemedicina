# Healing — plataforma de telemedicina

Projeto web desenvolvido com Django para aproximar pacientes e médicos em um único ambiente. A plataforma permite criar contas, cadastrar perfis médicos, disponibilizar horários, agendar consultas e compartilhar documentos relacionados às consultas.

> **Aviso:** este repositório está configurado para desenvolvimento local. As configurações atuais incluem `DEBUG = True` e uma `SECRET_KEY` definida no código; não use o servidor de desenvolvimento nem essas configurações em produção.

## Requisitos

- Git
- Python compatível com a versão fixada de Django (`6.1.1`) no `requirements.txt` — use Python 3.12 ou superior
- `pip` (incluído nas instalações atuais do Python)

## Clonar e instalar

Clone o repositório e entre na pasta do projeto:

```bash
git clone https://github.com/NicolasRaony06/healing_telemedicina_django_python.git
cd healing_telemedicina_django_python
```

Crie e ative um ambiente virtual. No Windows, pelo PowerShell:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

No Prompt de Comando do Windows, a ativação é:

```cmd
venv\Scripts\activate.bat
```

No macOS ou Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

Com o ambiente virtual ativado, instale as dependências:

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

As versões fixadas atualmente incluem Django, `asgiref`, Pillow, `sqlparse` e `tzdata`.

## Primeira execução

Na raiz do projeto e com o ambiente virtual ativado, aplique as migrações:

```bash
python manage.py migrate
```

Na primeira execução, esse comando cria localmente o arquivo `db.sqlite3` e cria as tabelas do Django e dos apps do projeto. Nas execuções seguintes, aplica eventuais migrações pendentes. O banco não precisa estar versionado no Git.

Crie uma conta administrativa para acessar o Django Admin:

```bash
python manage.py createsuperuser
```

Informe nome de usuário, e-mail (se solicitado) e senha quando o Django pedir. Em seguida, inicie o servidor local:

```bash
python manage.py runserver
```

Abra <http://127.0.0.1:8000/> no navegador. Para encerrar o servidor, use `Ctrl+C` no terminal. Para sair do ambiente virtual, execute `deactivate`.

As migrações do projeto já estão no repositório. `makemigrations` só é necessário quando modelos são alterados; depois de criar novas migrações, aplique-as com `migrate`.

## URLs da plataforma

Com o servidor em execução, use `http://127.0.0.1:8000` como endereço base:

| Caminho | Finalidade |
| --- | --- |
| `/` | Redireciona para a página inicial de pacientes |
| `/admin/` | Administração do Django (requer superusuário) |
| `/usuarios/cadastro/` | Cadastro de conta |
| `/usuarios/login/` | Entrar |
| `/usuarios/logout/` | Sair |
| `/pacientes/home/` | Página inicial e busca de médicos |
| `/pacientes/minhas_consultas/` | Consultas do paciente |
| `/pacientes/escolher_horario/<id_dados_medicos>` | Horários disponíveis de um médico |
| `/pacientes/agendar_horario/<id_data_aberta>/` | Agendar um horário |
| `/pacientes/consulta/<id_consulta>/` | Detalhes de uma consulta |
| `/pacientes/cancelar_consulta/<id_consulta>/` | Cancelar uma consulta |
| `/medicos/cadastro_medico/` | Cadastro do perfil médico |
| `/medicos/abrir_horario/` | Disponibilizar horários |
| `/medicos/consultas_medico/` | Consultas do médico |
| `/medicos/consulta_area_medico/<id_consulta>/` | Área de atendimento da consulta |
| `/medicos/finalizar_consulta/<id_consulta>/` | Finalizar consulta |
| `/medicos/add_documento/<id_consulta>/` | Enviar documento para uma consulta |

Substitua os trechos entre `< >` pelo identificador correspondente. O cadastro em `/usuarios/cadastro/` cria uma conta de usuário; o perfil médico é cadastrado separadamente em `/medicos/cadastro_medico/`.

## Organização do projeto

```text
healing_telemedicina_django_python/
├── healing/                 # Configurações, rotas principais e entrada WSGI/ASGI
├── usuarios/                # Cadastro, login e logout com o usuário padrão do Django
│   ├── migrations/
│   └── templates/
├── medico/                  # Perfis médicos, especialidades e horários disponíveis
│   ├── migrations/
│   └── templates/
├── paciente/                # Consultas de pacientes e documentos associados
│   ├── migrations/
│   └── templates/
├── templates/               # Templates compartilhados e parciais
│   ├── partials/
│   └── static/              # CSS e imagens estáticas servidas em /static/
├── media/                   # Diretório local de uploads; ignorado pelo Git
├── db.sqlite3               # Banco SQLite local, criado pelas migrações; ignorado pelo Git
├── manage.py                # Utilitário de administração do Django
└── requirements.txt         # Dependências Python fixadas
```

Os templates compartilhados estão em `templates/`; cada app também possui seus templates. O Django procura ambos porque o projeto configura o diretório compartilhado e `APP_DIRS = True`. Os arquivos estáticos do projeto ficam em `templates/static/`, configurado como diretório de arquivos estáticos. Arquivos enviados por usuários são guardados em `media/`, que é uma pasta de runtime local, ignorada pelo Git e criada quando necessária.

Os uploads seguem os diretórios definidos nos modelos:

- `media/rgs/`: imagens de documentos de identificação associados ao perfil médico;
- `media/cim/`: imagens da cédula de identidade médica;
- `media/fotos_perfil/`: fotos de perfil dos médicos;
- `media/documentos/`: arquivos associados às consultas.

## Estrutura do banco de dados

O projeto usa SQLite, configurado em `healing/settings.py`. O arquivo `db.sqlite3` fica na raiz do projeto, é criado localmente por `python manage.py migrate` e está fora do versionamento. O ORM do Django cria as tabelas de acordo com os modelos e migrações.

### Modelos do projeto

Os modelos do projeto usam a chave primária padrão do Django (`BigAutoField`). Os nomes de tabela abaixo são os nomes padrão gerados pelo Django:

| Tabela / modelo | Campos |
| --- | --- |
| `medico_especialidades` (`Especialidades`) | `id`; `especialidade` (texto, até 100 caracteres) |
| `medico_dadosmedico` (`DadosMedico`) | `id`; `crm` (até 30 caracteres); `nome` (100); `cep` (15); `rua` e `bairro` (100 cada); `numero` (inteiro); `rg`, `cedula_identidade_medica` e `foto` (imagens); `descricao` (texto); `valor_consulta` (decimal de ponto flutuante, padrão 100); `user_id` (FK para usuário Django); `especialidade_id` (FK para `medico_especialidades`) |
| `medico_datasabertas` (`DatasAbertas`) | `id`; `data` (data e hora); `agendado` (booleano, padrão `False`); `user_id` (FK para usuário Django) |
| `paciente_consulta` (`Consulta`) | `id`; `status` (`A` agendada, `I` iniciada, `F` finalizada ou `C` cancelada; padrão `A`); `link` (URL opcional); `paciente_id` (FK para usuário Django); `data_aberta_id` (FK para `medico_datasabertas`) |
| `paciente_documento` (`Documento`) | `id`; `titulo` (até 30 caracteres); `documento` (arquivo); `consulta_id` (FK para `paciente_consulta`) |

`usuarios` não define um modelo de usuário próprio: as contas são armazenadas no `User` fornecido por `django.contrib.auth`. O usuário pode ser paciente e, quando cadastra um perfil em `DadosMedico`, também atua como médico.

Os relacionamentos entre esses modelos são chaves estrangeiras. Os modelos de negócio declaram `on_delete=DO_NOTHING`; portanto, a exclusão de registros relacionados deve ser avaliada com cuidado.

De forma resumida, o relacionamento entre os dados é:

```text
User (Django) ── DadosMedico ── Especialidades
       │
       ├── DatasAbertas (horários do médico)
       │       └── Consulta ── User (paciente)
       │                 └── Documento
       └── ...
```

Além dessas tabelas, o Django mantém tabelas internas para autenticação, permissões, sessões e controle de migrações.
