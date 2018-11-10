Al momento non esiste ancora un plugin nativo per l'implementazione del tool in WordPress. E' però possibile implementarlo manualmente nel template in uso.<br>
Il nostro consiglio è quello di creare una tema child qualora si stesse usando un tema non sviluppato a mano.

## Implementazione

Come primo step, creare una directory all'interno della root del tema per tutti i file del plugin.<br>
Esempio: `wp-content/themese/nome-tema/fdc-cookie-law/`<br>
Caricare nella directory i seguenti file:
* jquery.fdCookieLaw.min.js
* fdCookieLaw.min.css
* docs.complete.json
* config.json

### Caricare il CSS

Aprire il file **function.php** del tema in uso e inserire la seguente funzione al suo interno

```php

/* CSS Style  - Register & Enqueue */
/* ========================================= */
function fdc_cookielaw_css() {

    wp_register_style('fdcCookieLaw', get_stylesheet_directory_uri() . '/fdc-cookie-law/fdCookieLaw.min.css', array(), true);
    wp_enqueue_style('owlCarousel');

}
add_action( 'wp_enqueue_scripts', 'childTheme_styles' );

```

### Caricare il Javascript

Aprire il file **function.php** del tema in uso e inserire la seguente funzione al suo interno

```php
/* JS Style - Register & Enqueue  */
/* ========================================= */
function fdc_cookielaw_js() {

    wp_register_script('fdcCookieLaw',  get_stylesheet_directory_uri() . '/fdc-cookie-law//jquery.fdCookieLaw.js', array('jquery'),'1.5.0', true);
    wp_enqueue_script('fdcCookieLaw');

}

add_action( 'wp_enqueue_scripts', 'childTheme_scripts' );
```

### Inizializzare il plugin

Per inizializzare il plugin al fine di attivare tutte le funzioni del plugin, aprire il file Javascript del template e inserire la seguente funzione

```javascript

function cookieBanner() {
    
    var cookie_wrapper = jQuery('#cookiePolicy'),
        privacy_wrapper = jQuery('#privacy_policy'),
        docs: "/wp-content/themes/nome-tema/fdc-cookie-law/docs.complete.json",
        config: "/wp-content/themes/nome-tema/fdc-cookie-law/config.json";

    jQuery('body').fdCookieLaw({
        docs: docs,
        config: config,
        debug: true
    });

    if (cookie_wrapper.length > 0) {
        cookie_wrapper.fdCookieLaw({
            page: "cookie",
            docs: docs,
            config: config,
            bootstrap: false,
            banner: false,
            debug: true
        });
    }

    if (privacy_wrapper.length > 0) {
        privacy_wrapper.fdCookieLaw({
            page: "privacy",
            docs: docs,
            config: config,
            bootstrap: false,
            banner: false,
            debug: true
        });
    }

}

$(function(){
  cookieBanner();
});
```

### Creare le pagine in Wordpress

Dal pannello di amministrazione di WordPress, creare due pagine:
* Cookie Policy
* Privacy Policy

Nella pagina **Privacy Policy** inserire nel contenuto un div con id #privacy_policy<br>
`<div id="privacy_policy"></div>`

Nella pagina **Cookie Policy** inserire nel contenuto un div con id #cookie_policy<br>
`<div id="cookie_policy"></div>`

### Personalizzare il file di configurazione

Arrivati a questo punto, personalizzare il file `config.json` secondo le necessità.