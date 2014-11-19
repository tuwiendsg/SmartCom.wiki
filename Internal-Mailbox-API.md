# Internal Mailbox API `/`

Note that this API is only used internally but can be used for testing purpose.

## REST API 

<table>
    <tr>
        <td>POST</td>
        <td>`/{id}`</td>
        <td>Add a new message from the mailbox for a specific peer id</td>
    </tr>
</table>

### POST`/{id}`

Add a new message from the mailbox for a specific peer id

**Parameter**:  
*id* required - defines the id of the peer

**Respond**:  
*200* message successfully added