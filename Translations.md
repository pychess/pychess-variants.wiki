## Introdution
This page intents to help people translating PyChess for their native language through a service named [Transifex](https://www.transifex.com/).

## Getting started
PyChess page in Transifex is https://www.transifex.com/gbtami/pychess-variants/. In this page you can see the status of current translations.

To start translating, you'll need a Transifex account. Go to https://www.transifex.com/accounts/signin/?next=/home/

For more information see [Getting Started](https://docs.transifex.com/getting-started-1/translators).

## Developers
1. Never mark variant names translatable!

2. Never commit translations to GitHub /lang/xy/LC_MESSAGES/*.po files! We always update translations from Transifex.

3. On server side PyChess uses [Babel](https://github.com/python-babel/babel) to mark strings translatable in Jinja2 templates.
You can read about it [here](https://phrase.com/blog/posts/i18n-advantages-babel-python/#Integration_with_Jinja2_templates)

4. On client side PyChess uses [gettext.js](https://github.com/guillaumepotier/gettext.js)
