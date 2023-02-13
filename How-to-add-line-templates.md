Hi, welcome to RMG Templates.

Since most templates from RMG are submitted by contributors who support us, to speed our process to accept any new templates contribution, we introduced our [interactive templates website](https://railmapgen.github.io/rmg-templates/) so you can now add or update templates of new or existing cities. Our bot will also simplify the process to open a change request.

The below part will help you understand how to use this interactive templates library and submit your templates correctly.

## Interactive template library

Working in progress.

## Legacy contribution process

Adding line templates can't be any easier.

1. Work on your line on the webpage.

2. Save it from `Downloads` -> `Configuration file`.

3. Packages them into a compressed file and upload them in the issue comments.

4. Prepare the name of the metro.

    > `saopaulometro` is the abbreviation of the metro. (São Paulo Metro for this case.)

   ```json
    {
        "id": "saopaulometro",
        "name": {
            "en": "São Paulo Metro",
            "pt": "Metrô de São Paulo",
            "zh-Hans": "圣保罗地铁",
            "zh-Hant": "聖保羅地鐵"
        }
    }
   ```

    > Line names in English, and their own language (mandatory if applicable), and any more if you like (optional).

    > `pt` is Portuguese's 639-1 language code, see [ISO 639-1 language codes](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) for more details.

5. Prepare the name of the lines.

    ```json
    {
        "saopaulometro": [
            {
                "filename": "sp1",
                "name": {
                    "en": "Line 1",
                    "pt": "Linha 1",
                    "zh-Hans": "1号线",
                    "zh-Hant": "1號線"
                }
            },
            {
                "filename": "sp2",
                "name": {
                    "en": "Line 2",
                    "pt": "Linha 2",
                    "zh-Hans": "2号线",
                    "zh-Hant": "2號線"
                }
            },
            ...
        ]
    }
    ```

    > `saopaulometro` is the abbreviation of the metro. (São Paulo Metro for this case.)

    > `sp1` after `filename` is the file name of the previously uploaded JSON file. (We recommend an abbreviation of the city and its line number.)

    > Line names in English, and their own language (mandatory if applicable), and any more if you like (optional).

6. [Open an issue](https://github.com/railmapgen/rmg-templates/issues/new) with text in steps 4 and 5 and a compressed file with JSON lines.