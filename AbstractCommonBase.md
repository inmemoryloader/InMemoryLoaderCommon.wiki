Abstrakte Klasse die alle Methoden enthält um die Erweiterungen, die mit diesem Package ausgeliefert werden, nutzen zu können. Alle Methoden sind synchron und asynchron implementiert wobei klar die asynchrone Variante zu bevorzugen ist. Im Projekt `InMemoryLoaderCommon.CmdClient` kann man sich die entsprechenden Implemtierung "ab schauen", was auch empfohlen ist da nicht ALLE Methoden hier aufgelistet sind. Die Erweiterungen sind simpel und und einfach zu verstehen, wie vorab empfohlen - schaut Euch das CMD Programm an.


***
#### Die Komponente synchron initialisieren

`virtual bool SetInMemoryLoaderCommon()`

#### Die Komponente asynchron initialisieren

`virtual async Task<bool> SetInMemoryLoaderCommonAsync()`

#### Die Komponente synchron initialisieren

`virtual bool SetInMemoryLoaderCommon(string paramPath)`

#### Die Komponente asynchron initialisieren

`virtual async Task<bool> SetInMemoryLoaderCommonAsync(string paramPath)`


