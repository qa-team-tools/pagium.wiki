## hooks.ClickActionHook

```python
from pagium import Page
from pagium.hooks import ClickActionHook

class MyPage(Page):
    link = PageElement(by=By.TAG_NAME, value='a', hook=ClickActionHook)

with MyPage(wd, 'http://my-project') as page:
    page.link()
```

## hooks.SendEnterHook

arguments:
* text `string` not requred argument

```python
from pagium import Page
from pagium.hooks import SendEnterHook

class MyPage(Page):
    input = PageElement(by=By.TAG_NAME, value='input', hook=SendEnterHook)

    with MyPage(wd, 'http://my-project') as page:
        page.input('fill it and enter')
```
