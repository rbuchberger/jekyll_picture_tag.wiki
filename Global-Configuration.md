**All configuration is optional**. If you are happy with the defaults, you don't have to touch a
single yaml file.

Global settings are stored under the `picture:` key in `/_config.yml`.

**Example config:**

```yml
picture:
  source: "assets/images/fullsize"
  output: "assets/images/generated"
```

* **Source Image Directory**

  *Format:* `source: (directory)`

  *Example:* `source: images/`

  *Default:* Jekyll site root.

  To make writing tags easier you can specify a source directory for your assets. Base images in the
  tag will be relative to the `source` directory, which is relative to the Jekyll site root.

  For example, if `source` is set to `assets/images/_fullsize`, the tag
  `{% picture enishte/portrait.jpg --alt An unsual picture %}` will look for a file at
  `assets/images/_fullsize/enishte/portrait.jpg`.

* **Destination Image Directory**

    *Format:* `output: (directory)`

    *Example:* `output: resized_images/`

    *Default*: `generated/`

  Jekyll Picture Tag saves resized, reformatted images to the `output` directory in your compiled
  site. The organization of your `source` directory is maintained.

  This setting is relative to your compiled site, which means `_site` unless you've changed it.

* **Suppress Warnings**

    *Format:* `suppress_warnings: (true|false)`

    *Example:* `suppress_warnings: true`

    *Default*: `false`

  Jekyll Picture Tag will warn you in a few different scenarios, such as when your base image is
  smaller than one of the sizes in your preset. (Note that Jekyll Picture Tag will never resize an
  image to be larger than its source). Set this value to `true`, and these warnings will not be shown.

* **Use Relative Urls**

    *Format:* `relative_url: (true|false)`

    *Example:* `relative_url: false`

    *Default*: `true`

  Whether to use relative (`/generated/test(...).jpg`) or absolute
  (`https://example.com/generated/test(...).jpg`) urls in your src and srcset attributes.

  * **Use a CDN Url**

    *Format:* `cdn_url: (url)`

    *Example:* `cdn_url: https://cdn.example.com`

    *Default*: none

    Use for images that are hosted at a different domain or subdomain than the Jekyll site root. Overrides
    `relative_url`. Keep reading, the next option is important.

  * **CDN build environments**

    *Format:* `cdn_environments: (array of strings)`

    *Example:* `cdn_environments: ['production', 'staging']`

    *Default*: `['production']`

    It's likely that if you're using a CDN, you may not want to use it in your local development environment. This
    allows you to build a site with local images while in development, and still push to a CDN when you build for
    production by specifying a different [environment](https://jekyllrb.com/docs/configuration/environments/). 

    **Note that the default jekyll environment is `development`**, meaning that if you only set `cdn_url` and run
    `jekyll serve` or `jekyll build`, nothing will change. You'll either need to run `JEKYLL_ENV=production bundle exec
    jekyll build`, or add `development` to this setting.

* **Kramdown nomarkdown fix**

  *Format:* `nomarkdown: (true|false)`

  *Example:* `nomarkdown: false`

  *Default*: `true`

  Whether or not to surround j-p-t's output with a `{::nomarkdown}..{:/nomarkdown}` block when called
  from within a markdown file. This one requires some explanation, but you can probably just leave
  it enabled.

  Under certain circumstances, Kramdown (Jekyll's default markdown parser) will get confused by HTML
  and will subsequently butcher it. One instance is when you wrap a block level element (such as a
  `<picture>`) within a span level element (such as an anchor tag). This flag fixes that issue.

  You should disable this if one of the following applies:
    * You have changed the markdown parser to something other than kramdown.
    * You will never wrap your images with links within a markdown file, and it's important that
      your generated markup is pretty.
    * It's causing issues. If you're seeing stray `{::nomarkdown}` or garbled HTML, try disabling
      this and in either case please file a bug report!

  Kramdown is finicky about when it will or won't listen to the `nomarkdown` option, depending on the
  line breaks before, after, and within the block. The most general solution I've found is to remove
  all line breaks from j-p-t's output, giving the whole shebang on one line. It makes for ugly markup,
  but it's pretty much only ever seen by the browser anyway. If you know a better way to accomplish
  this, I'm all ears!

