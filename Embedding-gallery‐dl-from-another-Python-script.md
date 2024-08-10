
From another Python script, you can call gallery-dl to download your files easily. 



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



Discussion on this topic:
`https://github.com/mikf/gallery-dl/issues/5521
https://github.com/mikf/gallery-dl/issues/642
`