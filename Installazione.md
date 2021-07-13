L'applicazione console [TriggerAction](https://github.com/titobrasolin-ke/TriggerAction) non prevede una procedura di installazione, l'eseguibile può essere collocato insieme con le necessarie librerie in una cartella a scelta dell'utente e quindi invocato da riga di comando.

Il framework [Topshelf](http://docs.topshelf-project.com/en/latest/overview/) sul quale essa si basa ne consente tuttavia l'installazione e l'avvio come servizio Windows, sempre agendo da riga di comando, da parte di un utente con sufficienti permessi sul sistema.

Installazione del servizio:

    TriggerAction.exe install

Avvio del servizio:

    TriggerAction.exe start

Arresto del servizio:

    TriggerAction.exe stop

Disinstallazione del servizio:

    TriggerAction.exe uninstall

Ulteriori dettagli si trovano alla pagina [Topshelf Command-Line Reference](http://docs.topshelf-project.com/en/latest/overview/commandline.html).