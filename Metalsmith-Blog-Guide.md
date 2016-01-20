This guide outlines an approach to building a full blog with all the features of posts, tagging, and categories that you might find in a platform like WordPress. In fact, in this guide you'll be able to mimic a full WordPress site and leverage the Metalsmith ecosystem of plugins to build a blog without the painful experience of developing with WordPress. You'll also get to see a few cool CMS cloud APIs that allow you to manage your content from the cloud. We'll look at how to get the best performance out of the site and how to deploy it on something like S3.

## Goals

#### Blog Features

#### Templates
- Blog (Posts)
  - Create collections of posts [metalsmith-collections](https://github.com/segmentio/metalsmith-collections)
  - Create paginated collection groupings [metalsmith-paginate](https://github.com/RobinThrift/metalsmith-paginate)
  - Transform markdown to html (content) [metalsmith-markdown](https://github.com/segmentio/metalsmith-markdown) 
  - Render content into templates [metalsmith-layouts](https://github.com/superwolff/metalsmith-layouts)
- Single Post
  - Extract date and slug from filename [metalsmith-jekyll-dates](https://github.com/fortes/metalsmith-jekyll-dates)
  - Create excerpts [metalsmith-excerpts](https://github.com/segmentio/metalsmith-excerpts)
- [Page](https://codex.wordpress.org/Pages)
- [Categories](https://codex.wordpress.org/Category_Templates)
- [Tags](https://codex.wordpress.org/Tag_Templates)
  - [metalsmith-tags](https://github.com/totocaster/metalsmith-tags)
- [Author](https://codex.wordpress.org/Author_Templates)
- Archives
- Search
- Attachment
- 404
- RSS Feed
  - [metalsmith-feed](https://github.com/hurrymaplelad/metalsmith-feed)
- Sitemap
  - [metalsmith-sitemap](https://github.com/ExtraHop/metalsmith-sitemap)

#### Plugins

- Metadata
  - [metalsmith-metadata](https://github.com/segmentio/metalsmith-metadata)
  - Leverage the time from [moment](https://github.com/moment/moment/)
- Shortcodes
  - [metalsmith-flexible-shortcodes](https://github.com/RobinThrift/metalsmith-flexible-shortcodes)
- Bundled Javascript Widgets
  - [metalsmith-webpack](https://github.com/christophercliff/metalsmith-webpack)
  - [metalsmith-browserify](https://github.com/mpd106/metalsmith-browserify)
- Tag cloud
  - [metalsmith-wordcloud](https://github.com/ericstiles/metalsmith-wordcloud)
- Blogroll
- Categories
- Social Share
  - [AddToAny](https://www.addtoany.com/)

#### Themes
- Create a unique look for your Metalsmith site
- Take advantage of templates, template tags, and the WordPress Loop to generate different website results and looks
- Provide alternative templates for specific site features, such as category pages and search result pages
- Quickly switch between two site layouts, or to take advantage of a Theme or style switcher to allow site owners to change the look of your site

#### CMS APIs

- [contentful-metalsmith](https://github.com/contentful-labs/contentful-metalsmith)
- [metalsmith-firebase](https://github.com/cameronjroe/metalsmith-firebase)
- [metalsmith-prismic](https://github.com/mbanting/metalsmith-prismic)

#### SEO
- Permalinks
  - [metalsmith-permalinks](https://github.com/segmentio/metalsmith-permalinks)

#### Security

#### Performance
- [metalsmith-gzip](https://github.com/ludovicofischer/metalsmith-gzip)
- [metalsmith-html-minifier](https://github.com/whymarrh/metalsmith-html-minifier)

#### Deployment
- [metalsmith-s3](https://github.com/mwishek/metalsmith-s3)

#### Translation Support