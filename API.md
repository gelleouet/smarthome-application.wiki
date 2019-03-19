# Envoi des données

Content-type : application/json  
POST /device/publicChangeValueFromAgent

Insérer dans le body, le contenu du message :

`{    
    username: "", 
    applicationKey: "",  
    mac: "",  
    privateIp: "",  
    agentModel: "",  
    data: {  
        header: "deviceValue",  
	implClass: "", 
	mac: "",
	value: "",
	label: "",
	dateValue: "",
	metavalues: "",
	metadatas: "",
	timezoneOffset: "",
    }  
} ` 