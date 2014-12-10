# Message Information REST API `/`

## Message Information JSON Entity:

    {
        "key": {
            "type": "TASK",
            "subtype": "REQUEST"
        },
        "purpose": "Generic task message",
        "validAnswer": "Context specific answer",
        "validAnswerTypes": [
            {
                "type": "TASK",
                "subtype": "RESPONSE"
            },
            {
                "type": "TASK",
                "subtype": "ERROR"
            }
        ],
        "relatedMessages": [
            {
                "type": "TASK",
                "subtype": "STATUS"
            }
        ]
    }

## REST API 

<table>
    <tr>
        <td>GET</td>
        <td>`/?type=&lt;type&gt;&subtype=&lt;subtype&gt;`</td>
        <td>Get the message information for a message with a specific type and subtype</td>
    </tr>
    <tr>
        <td>POST</td>
        <td>`/`</td>
        <td>Add new message information for a message with a specific type and subtype</td>
    </tr>
</table>

### GET `/?type=<type>&subtype=<subtype>`

Returns the message information for a message with a specific type and subtype.

**Parameter**:  
*type* required - defines the type of the message
*subtype* required - defines the subtype of the message

**Respond**:  
*200* message information instance is returned in the body  
*404* there is no message information for this type and subtype combination

### POST `/`

Create a new message information for a given type and subtype (encoded in the body). If there is already such a message information, it will be overridden with this information.

**Parameter**:  
*body* required - instance of a message information JSON object

**Respond**:  
*200* resource has been created and the created message information is returned in the body