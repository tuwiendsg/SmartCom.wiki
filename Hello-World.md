The following Listing describes how to implement a "hello world" program with SmartCom. The program will send an email to a registered peer that says "Hello World!", the peer can respond by email with any message, which will be displayed in the console. The complete code is available here: [HelloWorldDemo.java](https://github.com/tuwiendsg/SmartCom/blob/master/smartcom-demo/src/main/java/at/ac/tuwien/dsg/smartcom/demo/HelloWorldDemo.java)

    public class HelloWorldDemo implements NotificationCallback {
    
        public static SmartCom helloWorld(String email) throws Exception {
    
            //initialize peerAuthenticationCallback
            //initialize peerInfoCallback
            //initialize collectiveInfoCallback
            
            //add a peer with id ’peer1’ that can receive emails
    
            SmartCom smartCom = new SmartComBuilder(
                peerAuthenticationCallback,
                peerInfoCallback,
                collectiveInfoCallback)
                .create();
    
            //get communication API
            Communication communication = smartCom.getCommunication();
    
            //register the notification callback API
            communication.registerNotificationCallback(new HelloWorldDemo());
    
            //register the input handler (pulls every second)
            communication.addPullAdapter(
                    new EmailInputAdapter(),
                    1000);
    
            //create message
            Message.MessageBuilder builder =
                    new Message.MessageBuilder()
                            .setType("TASK")
                            .setSubtype("REQUEST")
                            .setReceiverId(peerId)
                            .setSenderId(Identifier.component("DEMO"))
                            .setContent("Hello World!");
            Message msg = builder.create();
    
            //send the message
            communication.send(msg);
    
            return smartCom;
        }
    
        public void notify(Message message) {
            System.out.println("Received:" + message.toString());
        }
    }