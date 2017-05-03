1. Koostasime urli, mis proovis teha SQL injectionit (SELECT * FROM Users), see probleeme ei tekitanud ning meie rakendus oli turvaline.    

2. Üks kasutaja ei pääsenud ligi teise kasutaja andmetele. URLi muutes pole võimalik teise kasutaja andmeid näha. Kasutajaandmete edastamiseks kasutame me cookiesid.  

3. Lisaks testisime järgnevat:   

javascript:alert('Hello World!');  

javascript:alert(document.cookie);  

localhost:9000/#/goal?user=Peeter  

Kuna kasutame Aureliat ja cookiesid, siis meie URLidest ei ole võimalik infot kasutajate kohta välja lugeda.   

