> The goal of this page:
>
> 1. Setup a VirtualHost for local development environment.
> 2. Put the source code at anywhere you like instead of default DocumentRoot.
> 3. Access the local version by short url `http://capubbs/`.

1. Append `127.0.0.1 capubbs` to `/etc/hosts`.
2. Create a VirtualHost config file naming `capubbs.conf`.
  * The file should be located at:
    * For Mac: `/etc/apache2/other/capubbs.conf`.
    * For CentOS: `/etc/httpd/conf.d/capubbs.conf`.
  * Replace `[path/to/your/code]` by the path to your code.
    * e.g. for me is `/Users/huxuan/Code/CAPUBBS`.
  ```
  <VirtualHost *:80>
    DocumentRoot [path/to/your/code]
    ServerName capubbs
    <Directory [path/to/your/code]>
      Order allow,deny
      Allow from all
    </Directory>
  </VirtualHost>
  ```
3. Restart apache.
  * For both Mac and CentOS: `sudo apachectl restart`.
4. DONE! Just open any web browser and try `http://capubbs/`!
