## Introdution
This page intents to help people translating PyChess for their native language through a service named [Transifex](https://www.transifex.com/).

## Getting started
Pychess page in Transifex is https://www.transifex.com/gbtami/pychess-variants/. In this page you can see the status of current translations.

To start translating, you'll need a Transifex account. Go to https://www.transifex.com/accounts/signin/?next=/home/

For more information see [Getting Started](https://docs.transifex.com/getting-started-1/translators).

## Developers
1. Don't translate variant names

2. On server side pychess uses [Babel](https://github.com/python-babel/babel) to mark strings translatable in Jinja2 templates.
You can read about it [here](https://phrase.com/blog/posts/i18n-advantages-babel-python/#Integration_with_Jinja2_templates)

3. On client side pychess uses [gettext.js](https://github.com/guillaumepotier/gettext.js)