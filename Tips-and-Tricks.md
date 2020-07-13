# Gerando uma nova **SECRET_KEY**

Esta dica foi tirada [daqui](https://humberto.io/blog/tldr-generate-django-secret-key/).

```python
from django.core.management.utils import get_random_secret_key

print(get_random_secret_key())
```