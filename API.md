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