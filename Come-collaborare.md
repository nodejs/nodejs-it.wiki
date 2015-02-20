Il materiale tradotto del sito si trova nel branch website-pr del repository.

Il contenuto tradotto in italiano si trova nella folder content/it. Potete  
[visualizzarla online qui](https://github.com/iojs/iojs-it/tree/website-pr/content/it)

Se volete contribuire con delle correzioni, fate una fork di questo repository,
e modificate i file nella cartella content/it dal branch website-pr, dopodichè
fate una PR.

Vi raccomandiamo di seguire le nostre [regole di stile](https://github.com/iojs/iojs-it/wiki/Regole-di-stile)

Il sito è statico, ed il processo di build è organizzato tramite gulp. Dopo aver clonato il nostro repo,
eseguite: 

```sh
npm install
npm install -g gulp
gulp
```

Il contenuto sarà compilato e sarà visualizzabile su localhost:4657/it

* A questa pagina trovate [la spiegazione iniziale su come tradurre](https://github.com/iojs/website/blob/master/TRANSLATION.md)