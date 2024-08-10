# Developer Instructions

Most users do not need to build *gallery-dl* and can [download the builds](https://github.com/mikf/gallery-dl/releases/) or [install them](https://github.com/mikf/gallery-dl/wiki/Installation) normally. 

To run youtube-dl as a developer, you don't need to build anything either. Simply execute

>```bash
> python -m gallery_dl <url>
>```

To run a test, simply invoke your favorite test runner, or execute a test file directly; any of the following work:

- ```python test_results.py YOUR_CATEGORY```
- ```make test```

