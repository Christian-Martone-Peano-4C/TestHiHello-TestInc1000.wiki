# I threads

## TestHiHello :

i threads sono dei sottoprocessi che lavorano indipendentemente l'uno dall'altro. In questo esercizio l'obbiettivo era di stampare 10 volte sullo schermo le parole: "Hi" , "Hello".
Siccome i threads lavorano indipendentemente, vi è la possibilità che si verifichi qualche errore, in questo caso le parole verranno scritte in una sequenza non corretta. Ovvero:

es-

 Il thread Hi scrive n volte la parola, la CPU passa il controllo all' altro thread e scrive l altra parola n volte (Hello).
Creando così una sequenza non corretta delle parole.

## TestInc1000

In questo esercizio l'obbiettivo era quello di stampare sullo schermo la variabile di classe _count_ .
Questa variabile ha una allocazione fissa nella memoria, essa secondo il codice teoricamente dovrebbe avere come output finale 2000, ma inizialmente avremo un risultato pari a 0 o poco più. Questo perché una volta creato i thread essi verranno messi in pausa, e il thread principale (main) continuera e di conseguenza stamperà la variabile senza che i due sottoprocessi abbaino avuto la possibilità di incrementare la variabile.

Per ovviare a questo problema abbiamo aggiunto i metodi join che fermano il trhead main fino a quando i due thread non concludano il loro svolgimento. Però questo non basta, perché durante l'incrementazione della variabile, essa venga interrotta prima dell' incrementazione stessa, quindi quando il secondo thread andrà a leggere la variabile per incrementarla, esso leggerà ancora la variabile non aggiornata. Per risolvere ques'altro problema abbiamo aggiunto spostato l'operazione "_count ++_" e abbiamo reso questo metodo _syncronize_. Questa parola chiave non impedisce alla cpu di passare il cntrollo all'altro thread, ma bensì ci permette di rendere consapevole l'altro thread che il primo non è riuscit a cncludere l'aggiornamento della variabile, quindi prima di aggiornare la variabile, riconcede il controllo della CPU cosi facendo permette di aggiornare correttamente la variabile. 
