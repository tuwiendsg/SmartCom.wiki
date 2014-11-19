# Rest Adapter API `/rest`

## REST API 

<table>
    <tr>
        <td>POST</td>
        <td>`/`</td>
        <td>Create a new rest input adapter</td>
    </tr>
</table>

### POST`/`

Create a new rest input adapter that listens on a specific port and uri for incoming messages.

**Parameter (query parameter)**:  
*port* required - defines the port of the rest adapter   
*uri* required - defines the uri of the rest adapter

**Respond**:  
*200* adapter successfully created - Id is in the body of the response