Proyecto corregido por Assistant.
- Ejecutar en la carpeta que contiene manage.py
- Crear y activar venv:
    python -m venv venv
    venv\Scripts\activate.bat  (Windows CMD)  OR  source venv/bin/activate (bash)
- Instalar dependencias:
    pip install -r requirements.txt
- Migraciones e inicializar datos de ejemplo:
    python manage.py makemigrations
    python manage.py migrate
    python manage.py loaddata clientes/fixtures/initial_clientes.json
- Ejecutar servidor:
    python manage.py runserver
- Página de clientes: http://127.0.0.1:8000/clientes/
