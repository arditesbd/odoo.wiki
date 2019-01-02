HOST = db
USER = odoo
PASSWORD = odoo
ODOO_MASTER_PASS = abc123
RESET_ADMIN_PASSWORDS_ON_STARTUP = no



docker run -d -e POSTGRES_USER=odoo -e POSTGRES_PASSWORD=odoo POSTGRES_DB=postgres --name db-odoo postgres:10


/docker_data/odoo/dev/addons = /mnt/addons/extra
/docker_data/odoo/dev/backups = /mnt/backups
/docker_data/odoo/dev/data-dir = /mnt/data-dir
/docker_data/odoo/dev/logs = /mnt/logs