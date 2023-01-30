# :newspaper: Python NewsCollector - Usage Documentation

## What is NewsCollector?

NewsCollector is a Python algorithm for automated collection and comparison of news articles, as well as auto-generation of an HTML newsletter from the collected content.

#### Why NewsCollector?

As the internet has grown, the available **sources of information at our disposal have grown**. Nowadays, if you want to update yourself with the most important news of the day, you have a **vast variety news sources** to choose from. Since we have that many news sources at our disposal, instead of manually going through all the news content…

:point_right: With NewsCollector, we can let **automation** pick the top news stories from various newspapers for us, and nicely combine them into a single,  nicely looking newsletter.

:point_right: This let's us save valuable minutes of our time and makes sure we instantly get access to news that is actually relevant.

> :closed_book: Read more about how the algorithm of NewsCollector works in [my Medium article](TBD).

## How does NewsCollector work?

As input, we need to provide a list of news RSS source links and the NewsCollector will process these in 3 major steps:

* Scraping of RSS news sources
* Comparison of the scraped articles on similarity
* Fomatting and rendering of the final newsletter

If it finds **multiple** articles from **different sources** covering similar topics, these will be considered as being **relevant articles** and include them in the output newsletter.

> :closed_book: Read more about how the algorithm of NewsCollector works in [my Medium article](TBD).

## Basic Usage

You can run the NewsCollector algorithm as follows:

```Python
from newscollector import *

newsletter = NewsCollector('sources.json')
newsletter.create()
```

This will run the full NewsCollector pipeline by scraping the sources from the `sources.json` file and outputting the HTML newsletter. The `sources` parameter is required and has to be provided as Python `string`.

The `sources.json` file must contain a JSON formatted collection of RSS links from various online news providers. The more different news sources provided, the better NewsCollector will be able to caputre relevant articles. You can view the sample `sources.json` file [here](https://github.com/elisemercury/news-collector/blob/main/sources.json).

## CLI Usage

The NewsCollector can also be run directly via the CLI with the following parameters:

```python
newscollector.py [-h] -s SOURCES [-n [NEWS_NAME]] [-d [NEWS_DATE]] 
                 [-t TEMPLATE] [-o OUTPUT_FILENAME]
```

## Output

The NewsCollector will output an HTML newsletter with the most relevant articles it found while scraping the sources provided. 

The output newsletter will be saved as a file in the working directory under the filename `newsletter_YYYY-MM-DD.html` where the date is the respective date the NewsCollector scraped its articles from. You can adjust the date as well as the output filename by setting the `news_date` and the `output_filename` variables.

View a full sample newsletter in PDF format [here](https://github.com/elisemercury/news-collector/blob/main/sample_newsletter.pdf).

## Additional Parameters

You can customize the NewsCollector algorithm with the following optional parameters:

```Python
newsletter = NewsCollector(sources, news_name="Daily News", news_date=date.today(), 
                           template='newsletter.html', output_filename='default')
```

| Parameter | Type | Default Value | Other Values |
| ------ | :---: | :---: | ------ | 
| news_name | `str` | `'Daily News'` | any str |
| news_date | `str` | `date.today()` | any string in date format `'YYYY-MM-DD'` |
| template| `str` | `'newsletter.html'` | filename of any `html` template |
| output_filename | `str` | `'newsletter_<news_date>.html'` | filename to be used for the output `html` |

### news_name (str)

The title you would like to give to the output newsletter. By default, the title will be 'Daily News'.

### news_date (str)

The date for which the newsletter should be generated from. 

The articles will be scraped if their `publishedDate` in the RSS feed corresponds to `news_date`. This means that you can let NewsCollector generate a newletter based on articles that were published in the past. By default, NewsCollector will scrape the articles from today's date.

### template (str)

The HTML template NewsCollector will use to generate the output HTML newsletter. 

You can use the default template `newsletter.html` included in the repository, or use your own custom template. The template used by NewsCollector must be located within the `\templates` folder of the working directory (see **"Path Structure"** section for more details on the directory structures required by NewsCollector).

***Using a custom template***

When using a custom template, it should include standardized variable placeholders in certain positions within the HTML file. Upon rendering the newsletter, these placeholders will be filled by NewsCollector with the respective relevant article content it found. 

Variable placeholders should be surrounded by double curly brackets `{{ }}` as is done with Flask's `render_template()` function. You can read more about this in [Flask's documentation](https://flask.palletsprojects.com/en/2.2.x/quickstart/#rendering-templates).

Placeholder variables include the following:  
`{{news_name}}`, `{{news_date}}`, `{{sourceXX}}`, `{{urlXX}}`, `{{picXX}}`, `{{titleXX}}`, `{{bodyXX}}`, `{{clusterXX_Y_source}}` and `{{clusterXX_Y_url}}`

where:  
... `XX` ranges from `[00 to 05]`  
... `Y` ranges from `[0 to 2]`

The templates used by NewsCollector must be located within the `\templates` folder of the working directory.

For more details, I suggest looking into the default example template `newsletter.html` [here](https://github.com/elisemercury/news-collector/blob/main/templates/newsletter.html).

### output_filename (str)

The filename of the output HTML newsletter. By default, NewsCollector will output an HTML file with the filename which will include the respective date: `newsletter_<news_date>.html`, where `<news_date>` is replaced by the value of the parameter. As an example, the following would be the output newsletter filename for the 22nd of January: `newsletter_2023-01-22.html`.

You can set a custom output name by defining the `outout_filename` parameter to any string. Make sure to include `.html` in the filename so that the HTML newsletter can be properly rendered.

## Path Structure

NewsCollector makes use of a specific path structure when generating its newsletter. The structure should look as following:

```
- news-collector\
  newscollector.py
  - templates\
    newsletter.html
    newsletter.css
    - images\
      logo.png
```

Whether you use the standard `newsletter.html` template or use a custom template, it must be located within the `\templates` directory as this is the folder NewsCollector will use to search for the template. 

When using the standard template, the `newsletter.css` file, as well as the `logo.png` file must be located within the `templates\` folder as well.

> :closed_book: Read more about how the algorithm of NewsCollector works in [my Medium article](TBD).

-------

<p align="center"><b>
:heart: Open Source 
</b></p>