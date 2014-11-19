# Collective Info API `/collectiveInfo`

## Collective Info JSON Entity:

    {
      "id" : {
        "type" : "COLLECTIVE",
        "id" : "1",
        "postfix" : ""
      },
      "peers" : [ {
        "type" : "PEER",
        "id" : "Peer1",
        "postfix" : ""
      }, {
        "type" : "PEER",
        "id" : "Peer2",
        "postfix" : ""
      } ],
      "deliveryPolicy" : "TO_ALL_MEMBERS"
    }

## REST API 

<table>
    <tr>
        <td>GET</td>
        <td>`/{id}`</td>
        <td>Get the collective info for a collective with a given Id</td>
    </tr>
</table>

### GET `/{id}`

Returns a collective info for a collective with a given id. Returns a JSON object of collective info.

**Parameter**:  
*id* required - defines the id of the collective 

**Respond**:  
*200* collective info instance is returned in the body
*404* there is no collective with such an id