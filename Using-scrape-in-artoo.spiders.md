Please finish this wiki on how to use `scrape` in `artoo.spiders`, i.e., how to pass a configuration object for the `scrape` method that will be automatically called on the retrieved data by `artoo.spiders`.

This is a typical two step scraping. 

1. A list of urls is scrapped from an index page.
2. That url list is used by `artoo.spiders` to trigger series of HTTP requests to collect data from those urls (content pages).
   - On successful retrieving data from each url, `artoo.spiders` use the `scrape` method with the configuration object to retrieve only the needed data from the content pages. 

I got both scraping working, from the index page and content page, but don't know how to put them together. Please give the simplest example possible. If you can't think of a better example, you can use year 2014 Debian users Mailing Lists archive at https://lists.debian.org/debian-user/ as the example, in which the second scrapper is as simple as:

```javascript
var topicList = artoo.scrape('li>strong>a', {
  url: 'href',
  title: 'text'
});
```

Pleas help.
Thanks
