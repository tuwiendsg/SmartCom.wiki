# Collective API `/collective`

## Collective JSON Entity:

    {
        "id": "1",
        "peers": [],
        "deliveryPolicy": "TO_ALL_MEMBERS"
    }

## REST API 

<table>
    <tr>
        <td>GET</td>
        <td>`/{id}`</td>
        <td>Get a collective with a given id</td>
    </tr>
    <tr>
        <td>POST</td>
        <td>`/`</td>
        <td>Create a new collective (id is either set already or will be created)</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>`/`</td>
        <td>Update a collective</td>
    </tr>
    <tr>
        <td>PUT</td>
        <td>`/{collectiveId}/{peerId}`</td>
        <td>Add a peer with id 'peerId' to the collective with id 'collectiveId'</td>
    </tr>
    <tr>
        <td>DELETE</td>
        <td>`/{collectiveId}/{peerId}`</td>
        <td>Delete a peer with id 'peerId' from the collective with id 'collectiveId'</td>
    </tr>
    <tr>
        <td>DELETE</td>
        <td>`/{id}`</td>
        <td>Delete a collective with a given id</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>`/all`</td>
        <td>Get all available collectives</td>
    </tr>
    <tr>
        <td>DELETE</td>
        <td>`/all`</td>
        <td>Delete all collectives</td>
    </tr>
    <tr>
        <td>GET</td>
        <td>`/download`</td>
        <td>Download a file containing all available collectives</td>
    </tr>
    <tr>
        <td>POST</td>
        <td>`/upload`</td>
        <td>Upload a file containing a one or multiple collectives</td>
    </tr>
</table>

### GET `/{id}`

Returns a collective with a given id. Returns a JSON object of collective.

**Parameter**:  
*id* required - defines the id of the collective

**Respond**:  
*200* collective instance is returned in the body
*404* there is no collective with such an id

### POST `/`

Create a new collective. If the id is empty, a new one will be created, otherwise the defined one will be used. Note that if this id already exists, status code 409 will be returned.

**Parameter**:  
*body* required - instance of a collective JSON object

**Respond**:  
*200* resource has been created and the created collective (with id) is returned in the body     
*409* resource could not be created because the id already exists

### PUT `/`

Updates an existing collective. Note that it is not possible to change the ID. Returns a JSON object of collective.

**Parameter**:  
*body* required - instance of a peer JSON object

**Respond**:  
*200* collective instance is returned in the body
*404* there is no such collective

### PUT `/{collectiveId}/{peerId}`

Add a peer with id 'peerId' to the collective with id 'collectiveId'. Note that it is not checked if the peer really exists!

**Parameter**:  
*collectiveId* required - id of the collective
*peerId* required - id of the peer

**Respond**:  
*200* collective instance is returned in the body
*404* there is no such collective

### DELETE `/{collectiveId}/{peerId}`

Delete a peer with id 'peerId' from the collective with id 'collectiveId'.

**Parameter**:  
*collectiveId* required - id of the collective
*peerId* required - id of the peer

**Respond**:  
*200* collective instance is returned in the body
*404* there is no such collective

### DELETE `/{id}`

Deletes a collective with a given id. Returns a JSON object of deleted collective.

**Parameter**:  
*id* required - defines the id of the collective

**Respond**:  
*200* collective instance is returned in the body
*404* there is no collective with such an id

### GET `/all`

Returns all available collectives as a list of JSON objects.

**Respond**:  
*200* list of collective instances is returned in the body

### DELETE `/all`

Deletes all available collectives. Note: this action is irreversible!

**Respond**:  
*200* all collectives have been deleted

### GET `/download`

Download a file containing all available collective

**Respond**:  
*200* file is attached in the header of the response

### POST `/upload`

Upload a file containing collectives as JSON objects. Each line of the passed file corresponds to a single JSON object/collective! The optional parameter delete (default is true) defines if all the available collectives should be deleted before inserting the ones from the file.

**Parameter**:  
*file* required - parameter that defines the file with the collectives
*delete* optional (default is true) - defines if currently available collectives should be deleted

**Respond**:  
*200* collectives have been uploaded
*501* file could not be handled