cd ~/git/migasfree


Crear nuevo esquema (Ojo debe usarse la version South-0.7.4)
==========================
python migasfree/manage.py schemamigration server --auto --settings=migasfree.settings.production


Migrar al nuevo esquema:
========================
python migasfree/manage.py migrate server --settings=migasfree.settings.production



Echar atras esquema 13:
=======================
python migasfree/manage.py migrate server 0013 --settings=migasfree.settings.production
borrar server/migrations/0014_*



Error:The app 'server' does not appear to use migrations.
=========================================================
python migasfree/manage.py schemamigration server --auto  --settings=migasfree.settings.production




! These migrations are in the database but not on disk:
    <server: 0011_auto__del_devicefile__add_devicelogical__add_devicedriver__add_unique_>
 ! I'm not trusting myself; either fix this yourself by fiddling
 ! with the south_migrationhistory table, or pass --delete-ghost-migrations
 ! to South to have it delete ALL of these records (this may not be good).
=====================================================
python migasfree/manage.py migrate server 0011 --fake --delete-ghost-migrations --settings=migasfree.settings.production



Conocer en que "migracion" está la BD
=====================================
python migasfree/manage.py migrate server --list --settings=migasfree.settings.production
