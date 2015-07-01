Al momento non esiste una versione nativa del plugin per Joomla: &Egrave; possibile però integrare il pacchetto in modo manuale. L'operazione è molto semplice ma richiede alcuni passaggi necessari che devono essere eseguiti alla lettera. Prima di tutto sarà necessario scaricare il tool ed uplodare via ftp la cartella fdc-tool all'interno del vostro sito. 
Ai fini di questa guida utilizzeremo la directory *"media"* come contenitore del tool. 
Avremo quindi il tool in *"http://www.example.org/media/fdc-tool/"*.

Come secondo passo si dovrà poi procedere con l'integrazione del tool nel template.

### Intervento su Template
Aprite con un editor di testo il file **index.php** del template joomla che state utilizzando.
Come prima cosa integreremo il file javascript e il css nel head di joomla:
```php
$doc = JFactory::getDocument();
$doc->addStyleSheet($this->baseurl . '/media/fdc-tool/css/fdCookieLaw.css');
$doc->addScript($this->baseurl . '/media/fdc-tool/js/jquery.fdCookieLaw.js');
```

Sempre nel template inseriremo poi le seguenti righe per inizializzare il plugin su ogni pagina del sito:

```html
<script>
jQuery(document).on('ready',function() {
    jQuery('body').fdCookieLaw({
        config: "/media/fdc-tool/config.json",
        docs: "/media/fdc-tool/docs/docs.complete.json"
    });
}); 
</script>
```