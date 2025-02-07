# Developer Instructions

## Building 

Most users do not need to build *gallery-dl* and can [download the builds](https://github.com/mikf/gallery-dl/releases/) or [install them](https://github.com/mikf/gallery-dl/wiki/Installation) normally. 

## Running

To run gallery_dl as a developer, you don't need to build anything either. Simply execute

>```bash
> python -m gallery_dl <url>
>```

## Testing

To run a test, simply invoke your favorite test runner, or execute a test file directly; any of the following work:

- ```python test_results.py YOUR_CATEGORY```
- ```make test```


## Embedding 

From another Python script, you can call gallery-dl as a module (or library). 

>```python
> from gallery_dl import config, job
>
> config.load()  # load default config files
> config.set(("extractor",), "base-directory", "/tmp/")
> config.set(("extractor", "imgur"), "filename", "{id}{title:?_//}.{extension}")
>
> for url in urls:
>     job.DownloadJob(url).run()
> ```

Of course, you'll want to configure your various options available in the [Configuration options](https://github.com/mikf/gallery-dl/blob/master/docs/gallery-dl-example.conf). Here are some examples of settings that you can configure using config.set:

>```python
> config.set(('extractor',), "archive", '~/.gallery-dl/archive.sql')
> config.set(('extractor',), "base-directory", '~/downloads')
> config.set(('extractor', 'deviantart'), "image-range", '1-10')
> config.set(('extractor', 'deviantart'), "flat", False)
> config.set(('extractor', 'deviantart'), "metadata", True)
> config.set(
>     ('extractor',),
>     'postprocessors',
>     [
>         {
>             "name": "metadata",
>             "mode": "json",
>         }
>     ]
> )
> ```

You may want to add some logging to your script. Here is an example of how to do that:

>```python
> import logging
> from gallery_dl import output
>
> # initialze logging and setup logging handler to stderr
> output.initialize_logging(logging.INFO)
> # apply config options to stderr handler and create file handler
> output.configure_logging(logging.INFO)
> # create unsupported-file handler
> output.setup_logging_handler("unsupportedfile", fmt="{message}")
> ```



Previous discussions on this topic:
- [**Document how to use as library** #642](https://github.com/mikf/gallery-dl/issues/642)
- [**Using gallery-dl in a script, with options?** #1400](https://github.com/mikf/gallery-dl/issues/1400)
- [**Setting custom log handler when using gallery_dl as import** #4023](https://github.com/mikf/gallery-dl/issues/4023)
- [**Using arguments when running gallery-dl in python** #5521](https://github.com/mikf/gallery-dl/issues/5521)
- [**Save downloaded media in memory via Python API** #6932](https://github.com/mikf/gallery-dl/issues/6932)