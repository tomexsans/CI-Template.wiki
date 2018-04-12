Function uses static calls to method

`Template::set` `Template::load` `Template::json` `Template::redirect`

`Template::set`  is used to set the `template`,`partials`,`javascript`,`css`,`data`,`minify`,`compress`

* template = the main page to be used, it holds the main structure of the site
* partials = dynamic pages simillar to `$this->load->view` inside `$this->load->view`
* javascript = javascript _paths_ to be printed automatically either on the top or bottom with `<script>` tags
* css = css paths to be printed automatically with `<link rel>`
* data = the data 
* minify = minify removes white spaces
* compress = compress with `gzip` or `deflate`

`Template::load` is used to load the page simillar to `$this->load->view`

`Template::json` is used to print `JSON` string in case you dont want to print HTML

`Template::redirect` redirect to a page with flashdata
* `Template::redirect('path/to/redirect','Message to be saved','key');`
* the key will be automatically available to the `views` using the variable `$_FLASHDATA_{key}` where key is the string you set on the 3rd parameter