# NewsPost Model

This model represents a news post in the application.

## Fields

### header_image
- Type: `ImageField`
- Description: An image field for the header image of the news post.
- Upload path: `'news/images'`

### title
- Type: `CharField`
- Max length: 200
- Description: The title of the news post.

### created_at
- Type: `DateTimeField`
- Description: The date and time when the news post was created.
- Auto-generated value: `auto_now_add=True`

### tags
- Type: `TaggableManager`
- Description: A manager field from the `taggit` library, allowing tags to be associated with the news post.

### body
- Type: `TextField`
- Description: The main content or body of the news post.

## User Model

The `User` model used in this application is fetched dynamically using the `get_user_model()` method provided by Django. This allows the application to use the custom user model if one has been defined.

## Methods

### __str__()
- Description: Returns a string representation of the news post.
- Returns: The title of the news post.

## Usage Example

```python
from django.contrib.auth import get_user_model
from django.db import models
from taggit.managers import TaggableManager

User = get_user_model()


class NewsPost(models.Model):
    header_image = models.ImageField(upload_to='news/images')
    title = models.CharField(max_length=200)
    created_at = models.DateTimeField(auto_now_add=True)
    tags = TaggableManager()
    body = models.TextField()

    def __str__(self):
        return self.title
