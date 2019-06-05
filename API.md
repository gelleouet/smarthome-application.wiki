# Envoi des données

Content-type : application/json  
POST /api/device/push

Insérer dans le header : 
* Authorization : le token application (voir la liste des applications autorisées depuis les paramètres du compte > menu Applications)

Insérer dans le body le message au format JSON :

    {   
      "application": "", 
      "name": "",   
      "unite": "", 
      "metaname": "", 
      "datas" : [   
        {"value": ..., "timestamp": 15646464645},
        ...  
      ]  
    } 

* application [required:string]: nom/identifiant de l'application tierce. Elle doit correspondre au nom d'une application dans les applications authentifiées du compte BMHS
* name [required:string]: l'identifiant unique de l'objet, ie le champ mac de la fiche objet
* unite [optional:string] : l'unité de mesure des valeurs de cet objet
* metaname [optional:string] : si objet multi-value, précise le name/identifiant de la metadatas associée à la valeur envoyée
* datas : liste de valeurs datées  
  * value [required:string|numeric|integer] : valeur typée
  * timestamp [required:long] : millisecondes depuis le 01/01/1970


# Récupération des données

Content-type : application/json  
POST /api/device/fetch

Insérer dans le header : 
* Authorization : le token application (voir la liste des applications autorisées depuis les paramètres du compte > menu Applications)

Insérer dans le body le message au format JSON :

    {   
      "application": "", 
      "name": "",   
      "metaname": "", 
      "start": "",
      "end": "",
      "order": "",
      "limit: "",
      "offset": ""
    } 

* application [required:string]: nom/identifiant de l'application tierce. Elle doit correspondre au nom d'une application dans les applications authentifiées du compte BMHS
* name [required:string]: l'identifiant unique de l'objet, ie le champ mac de la fiche objet
* metaname [required:string] : "null" pour récupérer la valeur principale ou si objet single value, le nom de la metaname sinon
* start [optional:datetime] : date au format iso pour récupérer toutes les valeurs >= à cette date
* end [optional:datetime] : date au format iso pour récupérer toutes les valeurs <= à cette date
* order [optional:string] : asc (défaut) ou desc pour modifier le tri des valeurs
* limit [optional:int] : pour limiter le nombre de valeurs retournées. dans tous les cas, la valeur max (500) est appliquée pour paginer l'api
* offset [optional:int] : pour récupérer une page précise de la pagination (défaut = 0)

Si aucun des champs optionnels n'est renseigné, les 500 1ères valeurs du device sont retournées. En inversant le tri, les 500 dernières seront retournées

Si réponse OK (code http 200), le contenu JSON est retourné :

    {   
      "count": 0,
      "size": 0,
      "offset": 0,
      "datas": [
          {"value":14.0, "timestamp":1553900164484},
          ....
          {"value":14.0, "timestamp":1553900164484}
      ]
    } 

* count : le nombre total de valeurs en fonction des critères appliqués
* size : le nombre de valeurs retournées dans la réponse
* offset : l'index de pagination (le même que celui envoyé dans la requête)
* datas :
    * value : toujours nombre décimale (pour les booléens 0 ou 1)
    * timestamp : nombre de milliseconde depuis 1/1/1970


Si réponse erreur (code http 400), le contenu JSON est retourné :

    { "error": "message" }

