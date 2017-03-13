## What is Metalsmith?

Metalsmith will, with minimal setup, do the following:

1. Read a given source directory for files.
1. For each file, read any `frontmatter` metadata you may wish to provide.
1. Use any plugins you define and configure on each file, optionally.
1. Write the resultant file to your specified destination.

On its own, that process is not particularly valuable. All it's doing is reading and stripping the (optional) `frontmatter` from files and then copying those files to the destination directory. Making each file's contents and metadata available to a robust and flexible plugin architecture in step 3, however, is incredibly powerful.

One common use case would be to use two plugins to convert markdown into HTML and then put the resultant content and metadata into an HTML template. With those two steps, you have a very simple static site builder. A quick example of that might look like the following:

```js
// Get the base requirements: Metalsmith itself, metalsmith-markdown to parse
// the markdown files, and metalsmith-layouts to template the results.
var Metalsmith  = require('metalsmith');
var markdown    = require('metalsmith-markdown');
var layouts     = require('metalsmith-layouts');

// Fire off Metalsmith, telling it to start in the current directory
Metalsmith(__dirname)

	// Optionally define any site-wide metadata.
	// This then becomes available throughout each step as global metadata.
	.metadata({
		title: "A very simple static site"
	})

	// You can optionally define your source and destination directories—where 
	// to find the markdown files and put resultant HTML files, respectively.
	// By default, Metalsmith will read from './src' and write to './build'.
	// Changing either or both is pretty straightforward:
	//	.source('./contents')
	//	.destination('./dist')

	// Use markdown (required above) to process the content.
	.use(markdown())

	// Note that you could pass specific options to marked if you had specific
	// configuration needs for your markdown processor, like so:
	//	.use(markdown(
	//		"smartypants": true
	//	))


	// Use layouts (required above) to template the resultant content/
	.use(layouts({
		// Tell layouts which templating engine to use.
		// This option is required by metalsmith-layouts.
		engine: 'handlebars',

		// By default, each markdown file needs to identify which template to 
		// use in its frontmatter.
		// You could also define a default template here, if desired, and 
		// override it using frontmatter only when necessary. For example:
		//	default: 'default.hbs'
	}))

	// And, with our basic configuration and two tasks outlined above, run 
	// build() to start the process and let us know if anything goes amiss.
	.build(function(err, files) {
		if (err) { throw err; }
	});
```

The metadata—which is read from the frontmatter in the source file—is made available throughout each step as the source file is processed. So, in our example above, the source file could include a category key and value in its frontmatter and the handlebars template could make use of those categories when generating the corresponding html. Additionally, the template is likely to use the global metadata as a part of its `<title>` element, for example.

## Two ways to run Metalsmith: CLI vs. API

There are two distinct ways to run Metalsmith: Through the CLI using the command line and through the API using a node script. Both end up with the same results and you can choose which method best suits your needs, comfort level, and workflow.

### CLI

Running Metalsmith through the CLI involves installing Metalsmith globally using `npm install -g metalsmith` and creating a _metalsmith.json_ file for your project. The metalsmith.json file includes configuration for a given project and once you create it, you simply run `metalsmith` from the command line. Doing so will read your configuration file and run the steps you've outlined.

As an example, here's what the simple example site builder above would look like if used in a metalsmith.json file to configure the CLI:

__metalsmith.json__

```js
{
	"metadata": {
		"title": "A very simple static site"
	},
	"plugins": {
		"metalsmith-markdown": {},
		"metalsmith-layouts": {
			"engine": "handlebars",
		}
	}
}
```

That's it! It's not just the lack of comments that make it shorter, either. We don't have to `require()` or `use()` our plugins. We don't have to instantiate or `build()` Metalsmith or deal with any error-handling. We lose some flexibility to log additional messages or fire off additional tasks but in exchange we only need a simpler set of configuration directives.

### API

Running Metalsmith via the API involves installing Metalsmith locally (with something like `npm install --save-dev metalsmith`) and creating your own node script that defines the configuration and, ultimately, runs `metalsmith.build()`. This allows you to create slightly more complex workflows. Once you create your script (let's call it _example.js_ for this example), you simply run it in node: `node example`. The very simple site builder example above is using the API approach and the super steamlined, comment-free version would look pretty similar to the CLI example above:

__example.js__

```js
var Metalsmith  = require('metalsmith'),
	markdown    = require('metalsmith-markdown'),
	layouts     = require('metalsmith-layouts');
Metalsmith(__dirname)
	.metadata({
		title: "A very simple static site"
	})
	.use(markdown())
	.use(layouts({
		engine: 'handlebars',
	}))
	.build(function(err, files) {
		if (err) { throw err; }
	});
```

### Which method is right for me?

There's no clear answer for that. The good news, however, is that you have options. CLI usage may be slightly easier to set up and is based upon configuration and convention. API usage may be slightly more flexible and is based upon more traditional code. Your preference and requirements will determine which works best for you and, ultimately, you should get the same end result, either way.

Generally, most plugins _should_ be created with support for both methods. In practice, you may run into some plugins which only support one method or the other. If that's the case, it never hurts to open an issue and ask the plugin's maintainer to support both options.