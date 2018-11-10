Al momento non esiste ancora un plugin nativo per l'implementazione del tool in WordPress. E' però possibile implementarlo manualmente nel template in uso.<br>
Il nostro consiglio è quello di creare una tema child qualora si stesse usando un tema non sviluppato a mano.

## Implementazione

Come primo step, creare una directory all'interno della root del tema per tutti i file del plugin.<br>
Esempio: `wp-contents/themese/nome-tema/fdc-cookie-law/`<br>
Caricare nella directory i seguenti file:
* jquery.fdCookieLaw.min.js
* fdCookieLaw.min.css
* docs.complete.json
* config.json

Aprire poi il file **function.php** del tema in uso e inserire le seguenti funzioni al suo interno

```php

/* CSS Style  - Register & Enqueue */
/* ========================================= */
function fdc_cookielaw_css() {

    wp_register_style('fdcCookieLaw', get_stylesheet_directory_uri() . '/fdc-cookie-law/fdCookieLaw.min.css', array(), true);
    wp_enqueue_style('owlCarousel');

}
add_action( 'wp_enqueue_scripts', 'childTheme_styles' );

```

```php
/* JS Style - Register & Enqueue  */
/* ========================================= */
function fdc_cookielaw_js() {

    wp_register_script('fdcCookieLaw',  get_stylesheet_directory_uri() . '/fdc-cookie-law//jquery.fdCookieLaw.js', array('jquery'),'1.5.0', true);
    wp_enqueue_script('fdcCookieLaw');

}

add_action( 'wp_enqueue_scripts', 'childTheme_scripts' );
```