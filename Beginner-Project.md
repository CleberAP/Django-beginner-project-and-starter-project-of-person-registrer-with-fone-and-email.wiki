# Django - Beginner Project

Para este tutorial você pode fazer o download das pastas disponibilizadas neste repositório. 

## Passo-a-passo
Este tutorial está sendo escrito dia-após-dia para orientar os iniciantes e entusiastas no uso do **Framework Django**.

### Criando o projeto e o aplicativo principal

Nesta etapa abra o cmd (Windows) ou Terminal (Linux) para inserir os comandos apresentados abaixo:

1. crie o projeto ‘django_ini’ no diretório escolhido:

>`django-admin startproject django_ini`

2. vá para o diretório do projeto criado:

>`cd django_ini`

3. crie as entidades dos aplicativos padrão do atributo tipo lista **INSTALLLED_APPS** definido no arquivo ‘**settings.py**’ com o comando abaixo para criar as tabelas dos modelos no banco de dados:

>`python manage.py migrate`

4. crie o aplicativo principal ‘**mainpage**’ que será a página inicial de exibição.

>`python manage.py startapp mainpage`

5. Configure o arquivo ‘**settings.py**’ para registrar o aplicativo criado.
Em **INSTALLED_APPS** insira *‘mainpage.apps.MainpageConfig’*. O final deverá ficar como abaixo:

	`INSTALLED_APPS = [`

	    'django.contrib.admin',

	    'django.contrib.auth',

	    'django.contrib.contenttypes',

	    'django.contrib.sessions',

	    'django.contrib.messages',

	    'django.contrib.staticfiles',

	    'mainpage.apps.MainpageConfig',
	`]`

### Criando a primeira visualização

1. vá ao diretório criado ‘*django_ini\mainpage*’;
2. abra o arquivo ‘**views.py**’ e crie o método que renderiza a página que será exibida de modo que o conteúdo fique como a seguir:

	`from django.shortcuts import render`
	
	`def index(request):`

    		template = 'mainpage/index.html'
		
    		num_persons = 0

    		context = {
        		'message': "Hi! You are on the main screen.",
        		'num_persons': num_persons,
        		}

    		return render(request, template, context)`


3. ainda no diretório ‘*django_ini\mainpage*’ crie uma pasta com o nome ‘**templates**’;

4.