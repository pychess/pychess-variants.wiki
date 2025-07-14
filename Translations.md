## Introdution
This page intends to help people translating PyChess for their native language through a service named [Transifex](https://www.transifex.com/).

## Getting started
PyChess page in Transifex is https://explore.transifex.com/gbtami/pychess-variants/. In this page you can see the status of current translations.

To start translating, you'll need a Transifex account. Go to https://www.transifex.com/accounts/signin/?next=/home/

For more information see [Getting Started](https://docs.transifex.com/getting-started-1/translators).

## Tips
Variabilized strings are marked differently in server (.py .html) and client (.js) side code because they use different tools for translation.

Strings coming from .js code may look like ```"%1 game in play"```

Strings coming from .html code may look like ```"1%(count)s game"```

Plural forms need special attention. Example translation of "%1 hour ago" and "%1 hours ago"
![%1 hour ago](https://raw.githubusercontent.com/gbtami/pychess-variants/master/static/images/plurals2.png)
![%1 hours ago](https://raw.githubusercontent.com/gbtami/pychess-variants/master/static/images/plurals1.png)




You have to preserve the ```"%1 "``` and ```"1%(count)s "``` parts unmodified in your translations (including trailing space!)

## Developers
1. Never mark variant names translatable!

2. Never commit translations to GitHub /lang/xy/LC_MESSAGES/*.po files! We always update translations from Transifex.

3. On server side PyChess uses [Babel](https://github.com/python-babel/babel) to mark strings translatable in Jinja2 templates.
You can read about it [here](https://phrase.com/blog/posts/i18n-advantages-babel-python/#Integration_with_Jinja2_templates)

4. On client side PyChess uses [gettext.js](https://github.com/guillaumepotier/gettext.js)
