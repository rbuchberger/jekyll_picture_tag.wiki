The basic idea behind using JPT is that you write presets, which you can then call from the liquid tag (`{% picture (...) %}`) in your site. Presets are just named collections of settings for things like image resolution and format. JPT provides a pretty reasonable default preset (which will be miles better than just dropping in a 5mb .jpg directly), but if you want to do some of the cooler stuff (like webp) you'll need to modify it a bit.

For one-off settings, you can also pass arguments to the liquid tag.

# Directory

* [[Installation]]
* [[Using Liquid Tags|Liquid Tag Usage]]
* [[Global Configuration]]
* [[Writing Presets]]

***

* [[Migration guide|Migrating from versions prior to 1.0]]
* [[Kramdown headaches|Extra {::nomarkdown} tags or mangled html?]]
* [[Miscellaneous notes and FAQ]]