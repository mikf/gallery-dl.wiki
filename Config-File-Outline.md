## The structure of the gallery-dl configuration file

Configuration files for gallery-dl use a JSON-based file format.

### First steps
* If you're not familiar with it: [Configuration file introduction](https://github.com/mikf/gallery-dl#configuration), from gallery-dl's official *README*.
* Handling a JSON file: The [JSON](https://www.json.org/json-en.html) format is actually very simple. 
  - Every somewhat decent [text editor](https://en.wikipedia.org/wiki/List_of_text_editors), no matter your operating system, should be able to handle it. You don't need explicit support for JSON, but having JSON syntax highlighting etc. definitely helps a lot.
* "My local text editor sucks!": There is an online (in-browser) version of the cross-platform editor VS Code.
  - https://vscode.dev/  
  - Simply open a new file there (Main Menu (upper left corner), select *File* > *New File*; or use the *New Text File* button in Explorer View, right next to *OPEN EDITORS*), if you paste some JSON text into the editor it should automatically detect it and set the Language Mode accordingly.
    - If not: Set the Language Mode to JSON by hand: Either click on the field in the lower right corner, that says *Plain Text* by default to change this, *OR* use the command menu (Ctrl+Shift+P), choose *Change Language Mode* (should be right at the top, usually. If not, simply type "lang"), confirm with *Enter*, choose JSON, confirm with *Enter* again, et voilà, you are ready to go!
    - VSCode in JSON mode will automatically detect all syntax issues and problems, making the creation of a valid JSON config file very easy!
* Alternatively, use the more complicated way and check your config with online tools to validate a JSON text: Too many to list all, probably. But some examples:
  - https://jsonlint.com/
  - https://www.jslint.com/

### Examples to demonstrate the layout of a config file

##### Empty config file, just showing the different sections

```JSON
{
    "extractor":
    {

    },

    "downloader":
    {

    },

    "output":
    {

    },

    "postprocessor":
    {

    }

}
```


##### All Sections, including some basic options

```JSON
{
    "extractor":
    {
        "base-directory": "~/gallery-dl/",
        "archive": "~/gallery-dl/archive.sqlite3",

        "keywords": {"bkey": "", "ckey": ""},
        "keywords-default": "",

        "path-restrict": {
            "\\": "⧹",
            "/" : "⧸",
            "|" : "￨",
            ":" : "꞉",
            "*" : "∗",
            "?" : "？",
            "\"": "″",
            "<" : "﹤",
            ">" : "﹥"
        },

        "postprocessors": [
            {
                "name": "metadata",
                "mode": "tags",
                "whitelist": ["danbooru", "moebooru", "sankaku"]
            }
        ],




        "#": "All Extractor settings belong here"





    },

    "downloader":
    {

    },

    "output":
    {

    },

    "postprocessor":
    {

    }

}
```
###### Explanations for the options listed above:

- ["base-directory"](https://github.com/mikf/gallery-dl/blob/master/docs/configuration.rst#extractorbase-directory)
- ["archive"](https://github.com/mikf/gallery-dl/blob/master/docs/configuration.rst#extractorarchive)
- ["keywords"](https://github.com/mikf/gallery-dl/blob/master/docs/configuration.rst#extractorkeywords)
- ["keywords-default"](https://github.com/mikf/gallery-dl/blob/master/docs/configuration.rst#extractorkeywords-default)
- ["path-restrict"](https://github.com/mikf/gallery-dl/blob/master/docs/configuration.rst#extractorpath-restrict)

##### The options of gallery-dl can be specified on multiple levels of the configuration tree:

<table>
<tbody valign="top">
<tr><td>Base level:</td>
<td><code>extractor.&lt;option-name&gt;</code></td>
</tr>
<tr><td>Category level:</td>
<td><code>extractor.&lt;category&gt;.&lt;option-name&gt;</code></td>
</tr>
<tr><td>Subcategory level:</td>
<td><code>extractor.&lt;category&gt;.&lt;subcategory&gt;.&lt;option-name&gt;</code></td>
</tr>
</tbody>
</table>

***