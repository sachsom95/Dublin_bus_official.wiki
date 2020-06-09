<h3> Inheritance </h3>

Lets look at two different Html files:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">

    {% if title %}
    <title>Django Blog- {{title}}</title>
    {% else %}
    <title>Django Blog</title>
    {% endif %}

</head>
<body>

    {% for post in post %}
         <h1>{{ post.title }}</h1>
         <p>By {{ post.author }} on {{  post.date_posted }}</p>

    {% endfor %}

</body>
</html>
```

And compare this with the next Html file:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    {% if title %}
    <title>Django Blog- {{title}}</title>
    {% else %}
    <title>Django Blog</title>
    {% endif %}</head>
<body>
<h1>Blog About!</h1>
</body>
</html>
```

we see that both these files share almost 90 percent of code in such cases its best to use inheritance to make a website this is because it will be easier to maintain and if some global changes have to be made it can be done in a single file itself instead of going to each page to change it. Coding with inheritance is more robust:
For this lets make a base Html file which will be inherited by both the codes we shared above.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    {% if title %}
    <title>Django Blog- {{title}}</title>
    {% else %}
    <title>Django Blog</title>
    {% endif %}</head>
<body>

{% block content %}
{% endblock %}

</body>
</html>
```

So the base Html will have something called a 'block' this is where we add the elements which vary between sites.

Using inheritance on home.html and about.html
home.html:
```html
{% extends "blog/base.html" %}

{% block content %}
    {% for post in post %}
         <h1>{{ post.title }}</h1>
         <p>By {{ post.author }} on {{  post.date_posted }}</p>

    {% endfor %}
{% endblock content %}
```

and about.html:
```html
{% extends "blog/base.html" %}
{% block content %}
<h1> about hehe</h1>
{% endblock content%}
```
The example should be sufficient to understand everything.