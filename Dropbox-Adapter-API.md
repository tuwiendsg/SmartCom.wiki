# Dropbox Adapter API `/dropbox`

## REST API 

<table>
    <tr>
        <td>POST</td>
        <td>`/`</td>
        <td>Create a new dropbox input adapter</td>
    </tr>
</table>

### POST`/`

Create a new dropbox input adapter.

**Parameter**:  
*body* required - dropbox adapter config JSON object that defines the parameters of the adapter (see below)    
*interval* optional (default is 1000) - defines the time offset in milliseconds between two consecutive pulls    
*delete* optional (default is true) - defines if the adapter should be deleted after receiving a message

**Respond**:  
*200* adapter successfully created - Id is in the body of the response

## Dropbox Adapter Configuration JSON

    {
        "dropboxKey": "{KEY}",
        "dropboxFolder": "{FOLDER}",
        "fileName": "{FILE_NAME}",
        "type": "NEGOTIATION",
        "subtype": "RESPONSE",
        "conversationId": "{conversationId}
    }