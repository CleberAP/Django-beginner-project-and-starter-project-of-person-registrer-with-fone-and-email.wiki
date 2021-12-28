# Django - Beginner Project

Para este tutorial você pode fazer o download das pastas disponibilizadas neste repositório. 

## Passo-a-passo

### Criando o projeto e o aplicativo principal

1. crie o projeto ‘django_ini’ no diretório escolhido:

>`django-admin startproject django_ini`

2. vá para o diretório do projeto criado:

>`cd django_ini`

3. crie as entidades dos aplicativos padrão do atributo tipo lista INSTALLLED_APPS definido no arquivo ‘settings.py’ com o comando abaixo para criar as tabelas dos modelos no banco de dados:

>`python manage.py migrate`

4. crie o aplicativo principal ‘mainpage’ que será a página inicial de exibição.

>`python manage.py startapp mainpage`
