## matchers.has_text

### On page

```
from hamcrest import assert_that
from pagium.matchers import has_text

assert_that(page, has_text('some text'))
```

### On element

```
from hamcrest import assert_that
from pagium.matchers import has_text

assert_that(page.some_element, has_text('some text'))
```


## matchers.element_exists

```
from hamcrest import assert_that
from pagium.matchers import element_exists

assert_that(page.some_element, element_exists())
```

## matchers.url_path_equal

```
from hamcrest import assert_that
from pagium.matchers import url_path_equal

assert_that(wd_or_page, url_path_equal('/some/url/path'))
```

## matchers.url_path_contains

```
from hamcrest import assert_that
from pagium.matchers import url_path_contains

assert_that(wd_or_page, url_path_contains('/path'))
```

## matchers.match_regexp

### On page

```
from hamcrest import assert_that
from pagium.matchers import match_regexp

assert_that(page, match_regexp('[a-z]+'))
```

### On element

```
from hamcrest import assert_that
from pagium.matchers import match_regexp

assert_that(page.some_element, match_regexp('[a-z]+'))
```