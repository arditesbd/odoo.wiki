Procedure # 1

Execute the following sql in the pgadmin

DELETE FROM ir_attachment WHERE url LIKE '/web/content/%';



Procedure # 2

1. Login from the broken page and try with debug mode with assets. e.g. https://dev-odoo.arditesbd.com/web?debug=assets
2. find the 'attachment' action (settings/database structure/attachment)
3. go to list view (easier)
4. filter on all attachment which starts with /web/content (those represent your assets) (search with /web/content)
5. delete them all