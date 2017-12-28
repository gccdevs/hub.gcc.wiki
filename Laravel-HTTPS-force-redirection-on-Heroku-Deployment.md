# Instructions to set HTTPS redirections using Laravel on Heroku

After a long time torture and panic, I finally find a way to force HTTPS redirect on Heroku. 

## 1. Create HTTPS redirection middleware, which converts all HTTP requests to HTTPS.

```
<?php

namespace App\Http\Middleware;

use Closure;

class HttpsProtocol
{
    /**
     * Handle an incoming request.
     *
     * @param  \Illuminate\Http\Request  $request
     * @param  \Closure  $next
     * @return mixed
     */
    public function handle($request, Closure $next)
    {
        if (!$request->secure() && env('APP_ENV') === 'production') {

            return redirect()->secure($request->getRequestUri());

        }

        return $next($request);
    }
}
```

## 2. Add the middleware before loading each page.

Add this HttpsProtocol middleware to `http/kernel.php` so that it runs the middleware before loading each page. If the page is not secured, then direct to secured page.

```
    protected $middleware = [
        \Illuminate\Foundation\Http\Middleware\CheckForMaintenanceMode::class,
        \Illuminate\Foundation\Http\Middleware\ValidatePostSize::class,
        \App\Http\Middleware\TrimStrings::class,
        \Illuminate\Foundation\Http\Middleware\ConvertEmptyStringsToNull::class,
        \App\Http\Middleware\TrustProxies::class,
        \App\Http\Middleware\HttpsProtocol::class

    ];
```

## 3. (Setup Trusted Proxies](#trusted-proxy)

It is recommended if you know where your client ID is. 

Otherwise, set the trusted proxy to accept all, which is `'*'`. Or even accepting other IPs that being redirected, `'**'`.

For details about how the proxies works, please read the comments in the code snippet below.

  - Before setup proxies, publish the Fideloper Proxy first:

    ```
    php artisan vendor:publish --provider="Fideloper\Proxy\TrustedProxyServiceProvider"
    ```

  - After that, change the `config/trustedProxy.php` file to this: 

    ```
    <?php

    return [

        /*
         * Set trusted proxy IP addresses.
         *
         * Both IPv4 and IPv6 addresses are
         * supported, along with CIDR notation.
         *
         * The "*" character is syntactic sugar
         * within TrustedProxy to trust any proxy
         * that connects directly to your server,
         * a requirement when you cannot know the address
         * of your proxy (e.g. if using Rackspace balancers).
         *
         * The "**" character is syntactic sugar within
         * TrustedProxy to trust not just any proxy that
         * connects directly to your server, but also
         * proxies that connect to those proxies, and all
         * the way back until you reach the original source
         * IP. It will mean that $request->getClientIp()
         * always gets the originating client IP, no matter
         * how many proxies that client's request has
         * subsequently passed through.
         */

        /*
         * Or, to trust all proxies that connect
         * directly to your server, uncomment this:
         */
        'proxies' => '*',

        /*
         * Or, to trust ALL proxies, including those that
         * are in a chain of forwarding, uncomment this:
        */
        # 'proxies' => '**',

        /*
         * Default Header Names
         *
         * Change these if the proxy does
         * not send the default header names.
         *
         * Note that headers such as X-Forwarded-For
         * are transformed to HTTP_X_FORWARDED_FOR format.
         *
         * The following are Symfony defaults, found in
         * \Symfony\Component\HttpFoundation\Request::$trustedHeaders
         *
         * You may optionally set headers to 'null' here if you'd like
         * for them to be considered untrusted instead. Ex:
         *
         * Illuminate\Http\Request::HEADER_CLIENT_HOST  => null,
         * 
         * WARNING: If you're using AWS Elastic Load Balancing or Heroku,
         * the FORWARDED and X_FORWARDED_HOST headers should be set to null 
         * as they are currently unsupported there.
         */
        'headers' => [
    //        (defined('Illuminate\Http\Request::HEADER_FORWARDED') ? Illuminate\Http\Request::HEADER_FORWARDED : 'forwarded') => 'FORWARDED',
            Illuminate\Http\Request::HEADER_FORWARDED    => null, // not set on AWS or Heroku
            Illuminate\Http\Request::HEADER_CLIENT_IP    => 'X_FORWARDED_FOR',
            Illuminate\Http\Request::HEADER_CLIENT_HOST  => null, // not set on AWS or Heroku
    //        Illuminate\Http\Request::HEADER_CLIENT_HOST  => 'X_FORWARDED_HOST',
            Illuminate\Http\Request::HEADER_CLIENT_PROTO => 'X_FORWARDED_PROTO',
            Illuminate\Http\Request::HEADER_CLIENT_PORT  => 'X_FORWARDED_PORT',
        ]
    ];
    ```

## 4. Push to Github Master

If your application on Heroku is directly linked to Github. Then you should see the auto redirection after you pushed this change.