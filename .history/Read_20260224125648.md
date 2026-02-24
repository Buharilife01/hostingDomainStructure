# || === Note Down The Logic Behind The Hosting ===||

### .Env " Require "

* $_SERVER['CI_ENVIRONMENT'] = 'development';

### .htaccess " Require "

* RewriteRule ^(app|system|vendor|writable|tests|\.env) - [F,L]
* RewriteCond$1!^(assets)

### index.php "Require Path Either Inside The Htdocs Or = OUTSIDE ="

* require FCPATH .'app/Config/Paths.php';
