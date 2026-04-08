# || === Note Down The Logic Behind The Hosting ===||

### .Env " Require "

* $_SERVER['CI_ENVIRONMENT'] = 'development';

### .htaccess " Require "

* RewriteRule ^(app|system|vendor|writable|tests|\.env) - [F,L]
* RewriteCond$1!^(assets)

### index.php "Require Path Either Inside The Htdocs Or = OUTSIDE ="

* require FCPATH .'app/Config/Paths.php';

### The Buffer Flush (while (ob_get_level() > 0)){ ob_end_flush(); }) 

* removed two specific blocks of code that were forcing server to "speak" to the browser too early:
