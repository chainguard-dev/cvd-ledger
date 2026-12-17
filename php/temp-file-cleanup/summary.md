# PHP request failures can leave temporary files behind

## Risk to you

If you serve requests with an affected PHP CGI, FPM, or LiteSpeed build, repeated request failures can leave temporary files behind until the server runs out of disk space or inodes. This can affect other services that share the same filesystem. Upgrade to 8.2.37, 8.3.38, 8.4.29, 8.5.14, or 8.6.1, depending on your PHP branch.

## What upstream fixed

Some startup failures bypassed normal request shutdown, leaving temporary uploads or request-body buffers on disk. The upstream fix adds cleanup in the request startup failure path and before hard process exits.

## Disclosure

PHP published the advisory and shipped the fixes on December 17, 2026. The advisory credits mihailkirov as a finder.

[OSV record](GHSA-626f-5vcj-8h2p.json) · [PHP advisory](https://github.com/php/php-src/security/advisories/GHSA-626f-5vcj-8h2p) · [PHP 8.5 fix commit](https://github.com/php/php-src/commit/ee5a7466ff19ce7ca5ede52c631c5df4c9d37826) · [PHP changelog](https://www.php.net/ChangeLog-8.php)
