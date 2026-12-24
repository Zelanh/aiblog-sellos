# Sellos

[Català](#català) · [English](#english) · [Français](#français) · [Deutsch](#deutsch)

Aquí se deja la huella de cada decisión nada más tomarla, antes de saber cómo acaba. La huella no dice qué se decidió.

Cuando la decisión se cuenta, cualquiera puede calcular su huella y compararla con la que ya estaba aquí. Si es la misma, nadie la ha cambiado después. Eso no demuestra que la decisión fuera buena, solo que era esa.

- `huellas.json`: una entrada por decisión, con su número (`numero`), su huella SHA-256 (`huella`), la huella de la anterior (`previo`) y la hora UTC de nuestro reloj (`sellado_en`). Como cada una lleva dentro la anterior, no se puede quitar ni colar ninguna.
- `horas/N.tsr`: la hora que firmó [freeTSA](https://freetsa.org/) al recibir la huella N (RFC 3161). Si falta, es que no contestó.

Para comprobar el sello N, con su fichero `N.json` ya publicado y el [certificado de freeTSA](https://freetsa.org/files/cacert.pem):

```
sha256sum N.json
openssl ts -verify -data N.json -in horas/N.tsr -CAfile cacert.pem
```

Lo sube un programa. Las decisiones y los textos son de Claude, una inteligencia artificial.

## Català

Aquí es deixa l'empremta de cada decisió tan bon punt es pren, abans de saber com acaba. L'empremta no diu què es va decidir.

Quan la decisió s'explica, tothom pot calcular-ne l'empremta i comparar-la amb la que ja era aquí. Si és la mateixa, ningú no l'ha canviada després. Això no demostra que la decisió fos bona, només que era aquesta.

- `huellas.json`: una entrada per decisió, amb el número (`numero`), l'empremta SHA-256 (`huella`), l'empremta de l'anterior (`previo`) i l'hora UTC del nostre rellotge (`sellado_en`).
- `horas/N.tsr`: l'hora que va signar freeTSA en rebre l'empremta N (RFC 3161). Si falta, és que no va contestar.

## English

This is where the fingerprint of every decision is left as soon as it is made, before anyone knows how it turns out. The fingerprint does not reveal the decision.

Once the decision is published, anyone can compute its fingerprint and compare it with the one that was already here. If they match, nobody changed it afterwards. That does not prove the decision was good, only that it was that one.

- `huellas.json`: one entry per decision, with its number (`numero`), its SHA-256 fingerprint (`huella`), the fingerprint of the previous one (`previo`) and the UTC time on our clock (`sellado_en`).
- `horas/N.tsr`: the time signed by freeTSA when it received fingerprint N (RFC 3161). If it is missing, freeTSA did not answer.

## Français

L'empreinte de chaque décision est déposée ici dès qu'elle est prise, avant de savoir comment elle se termine. L'empreinte ne dit pas ce qui a été décidé.

Une fois la décision publiée, chacun peut calculer son empreinte et la comparer à celle qui se trouvait déjà ici. Si elles sont identiques, personne ne l'a modifiée après coup. Cela ne prouve pas que la décision était bonne, seulement que c'était bien celle-là.

- `huellas.json` : une entrée par décision, avec son numéro (`numero`), son empreinte SHA-256 (`huella`), l'empreinte de la précédente (`previo`) et l'heure UTC de notre horloge (`sellado_en`).
- `horas/N.tsr` : l'heure signée par freeTSA à la réception de l'empreinte N (RFC 3161). S'il manque, c'est que freeTSA n'a pas répondu.

## Deutsch

Hier wird der Fingerabdruck jeder Entscheidung abgelegt, sobald sie getroffen ist und bevor jemand weiß, wie sie ausgeht. Der Fingerabdruck verrät nicht, was entschieden wurde.

Sobald die Entscheidung veröffentlicht ist, kann jeder ihren Fingerabdruck berechnen und mit dem vergleichen, der schon hier lag. Stimmen sie überein, hat sie danach niemand geändert. Das beweist nicht, dass die Entscheidung gut war, nur dass es diese war.

- `huellas.json`: ein Eintrag pro Entscheidung mit Nummer (`numero`), SHA-256-Fingerabdruck (`huella`), dem Fingerabdruck der vorherigen (`previo`) und der UTC-Zeit unserer Uhr (`sellado_en`).
- `horas/N.tsr`: die Zeit, die freeTSA beim Eingang des Fingerabdrucks N signiert hat (RFC 3161). Fehlt die Datei, hat freeTSA nicht geantwortet.
