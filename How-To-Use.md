1) Add a File in `applications/libraries` or where your `libraries` directory is located
2) Load the library:
   1. You ca Add to `config/autoload.php` to autoload the library
   1. Or use `$this->load->library(array('template'))` on your specified controller

3) Change the config In template.php 

  `private $template_path = 'templates';	//must be inside the views_path directory	`

  `private $pages_path    = 'pages'      //must be inside the views_path directory`

4) create the template_path and pages_path directory on the views page

