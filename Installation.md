# Installation process

1. Create __.env__  

   * Copy from the __.env.sample__ 
   
   * Modify the database config and stripe information.

2. Install packages:
    ```
    composer install
    ```
    and dependencies:
    ```
    npm install
    ```
    Sometimes, please do delete `node_modules`, `vendor`, 'package-lock.json' and `composer.lock` first,
    
    and then execute the above two commands. 

3. Create API_KEY by running if there isn't a key:
    ```
    php artisan key:generate
    ```
    
4.  Migrate the database:
    ```
    php artisan migrate
    ```
    
5. Seeding to get dummy data:
    ```
    php artisan db:seed
    ```    
        
6. Queue, for sending email
    
    1. Remember to change the `QUEUE_DRIVE` setting in **.env** file
    ```
    QUEUE_DRIVER=database
    ```
    
    2. Run `queue listen` or `queue work`
    ```
    php artisan work
    php artisan work --tries=4 // with max attempts of four 
    ```

7. Schedulling tasks

    1. **Server development (Linux or Homestead)**, In order to run schedule properly every given timeframe, execute:
    ```
    * * * * * php /path-to-your-project/artisan schedule:run >> /dev/null 2>&1
    ```

    2. **Mac Development Environment**, In order to run schedule properly every given timeframe, open a new tab with same root directory of the project and run:
    ```
    while true; do php artisan schedule:run; sleep 60; done
    ```


# Deployment on Heroku

- Install ClearDB addon on heroku cli first. Addons can be installed either from cli or dashboard panel.

- Add ClearDB config at the start of `config/database`:
  ```
  // Production on  Heroku configs
  $url = parse_url(getenv("CLEARDB_DATABASE_URL"));

  $host = $url["host"];
  $username = $url["user"];
  $password = $url["pass"];
  $database = substr($url["path"], 1);
  ```

- Replace the default __mysql__ connection in`config/database.php` with the followings:
  ```
  'driver'    => 'mysql',
  'host'      => $host,
  'database'  => $database,
  'username'  => $username,
  'password'  => $password,
  'charset'   => 'utf8',
  'collation' => 'utf8_unicode_ci',
  'prefix'    => '',
  'strict' => true,
  'engine' => null,
  ```


# Virtual Environment

- If has [valet](https://laravel.com/docs/5.5/valet) installed,
  then use it is recommended to use valet to run in __dev__ mode.

- Alternatively, use php local server

  ```
  php artisan serve
  ```
  
  and run in [localhost](http://127.0.0.1:800)  
  
# Selected APIs

  ### 1. Sign up and pay with Stripe
  
  - __Payment and Sign up__ are integrate altogether with custom vue-strpe-elment.js
  
  ### 2. Email Service
  
  - __Order Confirmation__: When use purchase or pay for something, an email will be sent from server.
  
  - __Account Registration Confirmation__: Users are invited by existing users and a confirmation email will sent to the new user. By clicking the link in the email, users will be able to set their password and login the the admin system. 
  
# Packages Version

[Laravel](https://laravel.com/docs/5.5) version is _5.5_

[Vue](https://vuejs.org/v2/guide/) version is _2.5.*_

[Vuex](https://vuex.vuejs.org/en/intro.html) version is _3.0.*_

[Stripe](https://stripe.com.au) version is *5.7*