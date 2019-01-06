pg_dump -U odoo -W -F t masumbuilders > /var/lib/postgresql/data/masumbuilders_dump_file_06012019.tar

pg_restore -U odoo -W -F t -d masumbuilders1 /var/lib/postgresql/data/masumbuilders_dump_file_06012019.tar
