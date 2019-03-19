# Envoi des données

Content-type : application/json  
POST /api/device/push

Insérer dans le header : 
* Authorization : le token application affiché sur le profil de l'utilisateur

Insérer dans le body le message au format JSON :

    {   
      from: "", 
      name: "",
      label: "",    
      unite: "", 
      metaname: "", 
      metavalue: "", 
      datas : [   
        {value: "", timestamp: ""}  
      }  
    } 

* from: nom/identifiant de l'application/agent source 
* name: identifiant unique de l'agent (Ex : Raspberry) ou application à l'origin du message
* agentModel : nom/modèle de l'agent (Ex : Raspberry 3B+)
* data.header : "deviceValue" constante pour l'envoi de données pour un objet
* data.implClass : l'implémentation de l'objet. Voir les impls depuis le code source : https://github.com/gelleouet/smarthome-application/tree/master/src/groovy/smarthome/automation/deviceType (Ex : smarthome.automation.deviceType.Compteur)
* data.mac : l'identifiant unique de l'objet
* data.value : la valeur de l'objet à passer