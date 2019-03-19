# Envoi des données

Content-type : application/json  
POST /api/device/push

Insérer dans le header : 
* Authorization : le token application affiché sur le profil de l'utilisateur

Insérer dans le body le message au format JSON :

    {   
      from: "", 
      name: "",   
      unite: "", 
      metaname: "", 
      datas : [   
        {value: "", timestamp: ""},
        ...  
      }  
    } 

* from [required]: nom/identifiant de l'application/agent source. Cela peut être le mac d'un agent (ex : Raspberry) ou le nom d'une application tierce
* name [required]: l'identifiant unique de l'objet, ie le champ mac de la fiche objet
* unite [optional] : l'unité de mesure des valeurs de cet objet
* metaname [optional] : si objet multi-value, précise le name/identifiant de la metadatas associée à la valeur envoyée
* datas : liste de valeurs datées  
  * value : valeur typée (string, numeric, integer)  
  * timestamp : date au format ISO (ex : YYYY-MM-DD HH:mm:ss)  