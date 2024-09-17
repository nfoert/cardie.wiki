I needed to create a custom migration for the `Card` model's JSON data, here's the steps for doing that in case this process is needed in future.

First, create the blank migration file by using the following command
```
python manage.py makemigrations <name of app> --name <name of migration> --empty
```

You'll get something like this:
```python
from django.db import migrations


class Migration(migrations.Migration):

    dependencies = [
        ('main', '0011_migrate_card_v1_to_v2'),
    ]

    operations = [
    ]

```

Adjust the migration until you make it look something like this:
```python
from django.db import migrations

def migrate_json_data(apps, schema_editor):
    Model = apps.get_model('app name', 'model name')

    # Put the code for migrating the data here
    pass

class Migration(migrations.Migration):

    dependencies = [
        ('main', '0010_migrate_card_v0_to_v1'),
    ]

    operations = [
        migrations.RunPython(migrate_json_data)
    ]

```
I created a `migrate_json_data` function and added it to the `operations` list in the `Migration` class.

Finally, fill out `migrate_json_data` with the operations that needed to be applied to the model. You can see an example of a migration file I created [here](https://github.com/nfoert/cardie/blob/e731177d29d1aadb2bf81038a6a4b00ad991c87e/cardie/main/migrations/0010_migrate_card_v0_to_v1.py)

Once you're done with your migration you can apply it to your data using the following command:
```
python manage.py migrate
```