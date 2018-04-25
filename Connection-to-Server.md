Location: kabam.rotmg.messaging.imp.GameServerConcrete

Functions Used:
 - OnConnection()

Address: 
 - Production: 54.234.151.78 (ec2-54-234-151-78.compute-1.amazonaws.com)

Port: 2050

Step 1: Client initializes the encryptConnection()

Step 2: The client creates the new HelloMessage (Message sent to server upon connection)

Step 3: The client grabs all its necessary values and sets the variables

Things to note about step 3:
 - The GUID is the UserID
 - The GUID, Password and Secret are all encrypted RSA

Step 4: Finally after setting all the variables the client forwards this packet to the server.
