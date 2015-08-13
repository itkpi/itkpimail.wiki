Since engine is based on Django, Front-end should be developed using Django Templates language.
You can find out detailed documentation about language here: https://docs.djangoproject.com/en/1.8/topics/templates/

## Overview ##

Base template is located here: https://github.com/itkpi/itkpimail/blob/master/override_templates/base_public.html

All other pages are derived from base template in a way showed below:

    {% extends "base_public.html" %}
    {% load i18n %}

    {% block title %}{{ request.tenant.group.name }}{% endblock %}

    {% block extrahead %}
    {{ block.super }}
    <script>
        $(document).ready(function() {
            $('.dateinput').pickadate({
                format: "yyyy-mm-dd",
                clear: ''
            });
            $('.timeinput').pickatime({
                format: "HH:i",
                clear: ''
            });
        });
    </script>

    <link rel="stylesheet" href="/static/redactor/css/redactor.css">
    <script src="/static/events/js/codemirror.js"></script>

    {% endblock %}

    {% block content %}

    <h1>Content title</h1>
    <img src="{{ request.tenant.big_logo_url }}" style="float: right; width: 300px" />

    {% endblock %}

For example, event suggestion page https://github.com/itkpi/itkpimail/blob/master/events/templates/companies/suggest_public.html

## Adding static files ##
If you need some static files (like codemirror.js in example above), you can add them to the repository in directory of specific application as `/events/static/events` or `/blog/static/blog`, or in general location `/itkpimail/static`.

For example

  * `/events/static/events/js/codemirror.js` will be accessible as `<script src="/static/events/js/codemirror.js"></script>`
  * `/blog/static/blog/js/ext.js` - as `<script src="/static/blog/js/ext.js"></script>`
  * `/itkpimail/static/css/theming.css` - as `<link rel="stylesheet" href="/static/css/theming.css">`
