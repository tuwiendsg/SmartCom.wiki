# Peer Authentication API `/peerAuth`

## REST API 

<table>
    <tr>
        <td>GET</td>
        <td>`/{id}`</td>
        <td>Verify if the password provided in the header is valid for the id</td>
    </tr>
</table>

### GET `/{id}`

Verify if the password provided in the header is valid for the id. Returns true (password correct) or false (password incorrect)

**Parameter**:  
*id* required - defines the id of the peer
*password* required - header parameter that defines the password of the peer

**Respond**:  
*200* request successful - response in the body (true if password correct, false otherwise)