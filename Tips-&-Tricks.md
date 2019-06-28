### Making Model Changes
- Change your models (in models.py).
- Run `python manage.py makemigrations` to create migrations for those changes
- Run `python manage.py migrate` to apply those changes to the database.
- [Django Doc](https://docs.djangoproject.com/en/2.2/intro/tutorial02/)

Reminders
- Need to add model to `admin.py` in order for them to show up in admin site
- flush db: `python manage.py flush`
    - deletes admin data, too, though. So use `python manage.py createsuperuser`
- if getting `ValueError`s after trying to `migrate`, delete all migrations under `migrations/`
(except `__init__.py`) and `makemigrations` and `migrate` again
- ^ might also have to delete sqlite3 db

### Listing key, values in POST
```
        for key, value in request.POST.items():
            print('Key: %s \n Value: %s' % (key, value))
```

### Query Examples
```python manage.py shell
from pings.models import Company, Guest, Ping
Company.objects.all()
Guest.objects.all().filter(roomNumber=349)
Guest.objects.all().filter(lastName='Hopper')
Ping.objects.all()[:2]
Guest.objects.all().order_by('startTimestamp')[:2] # first two guests to have checked in

# Get count of pings per company
from django.db.models import Count
q = Ping.objects.annotate(Count('company'))
q[1].company_count # for second company in set

# order book query set by number of authors that have contributed
Book.objects.annotate(num_authors=Count('authors')).order_by('num_authors')

# Number of Pings with 'testing' subject. Requires field to be TextField
Ping.objects.filter(subject="testing").count()

# Number of Pings that Comany with id 999 has:
Ping.objects.filter(company=999).aggregate(Count('company'))
    {'company__count': 3}
```
