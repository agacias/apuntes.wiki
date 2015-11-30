cd ~/git/migasfree/migasfree

django-admin.py makemessages -l es

poedit locale/es/LC_MESSAGES/django.po

django-admin.py compilemessages