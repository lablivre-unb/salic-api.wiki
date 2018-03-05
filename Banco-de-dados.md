Acessar o banco de dados local com SQLite:
==========================================

No arquivo salic_api/models/base.py altere os valores das seguintes variaveis:

use_sqlite = True

No arquivo salic_api/models/base.py altere os valores das seguintes variaveis:

SQL_DRIVER = 'sqlite'

DATABASE_HOST = env.get('DATABASE_HOST', '')

DATABASE_USER = env.get('DATABASE_USER', '')

DATABASE_PASSWORD = env.get('DATABASE_PASSWORD', '')

DATABASE_NAME = env.get('DATABASE_NAME', '')

DATABASE_PORT = env.get('DATABASE_PORT', '1433')


Acessar o banco de dados local pela VPN:
==========================================

Certifique-se de que a VPN esteja conectada

No arquivo salic_api/models/base.py altere os valores das seguintes variaveis:

use_sqlite = False

No arquivo salic_api/models/base.py altere os valores das seguintes variaveis:

SQL_DRIVER = 'pyodbc'

DATABASE_HOST = env.get('DATABASE_HOST', 'localhost')

DATABASE_USER = env.get('DATABASE_USER', '[nome_de_usuário]')

DATABASE_PASSWORD = env.get('DATABASE_PASSWORD', '[senha]')

DATABASE_NAME = env.get('DATABASE_NAME', '')

DATABASE_PORT = env.get('DATABASE_PORT', '9000')

*** Os campos com colchetes "[]" devem ser substituídos pelos valores indicados.
