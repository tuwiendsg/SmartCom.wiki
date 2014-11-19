# Adapter API (general) `/`

## REST API 

<table>
    <tr>
        <td>DELETE</td>
        <td>`/{id}`</td>
        <td>Delete an adapter with a given id</td>
    </tr>
</table>

### DELETE `/{id}`

Deletes an adapter with the given Id.

**Parameter**:  
*id* required - defines the id of the adapter

**Respond**:  
*200* adapter successfully deleted    
*404* adapter does not exist