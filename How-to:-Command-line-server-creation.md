In this tutorial we will automate the creation of a server and the initial Chef contact. It is assumed that you have followed the previous “How to: …” tutorials. 

####Adjusting the public key

Weird enough, Azure will not accept your public key that you created in “how to: CI CD” if you create the server through a command line. Therefor the first step is to convert your public key to PEM format. To do this, you will need a running Ubuntu VM (or native if you have that). Next, we will connect to the VM through ssh as described in “How to: CI CD”. Create a directory and navigate into it. Next you need to transfer your private key to the VM. Then you will run the following command

    openssl req -x509 -key path/to/your/key -nodes -days 365 -newkey rsa:2048 -out keyName.pem

You can skip most of the questions with a period (.), but at least one question must be answered (I chose the email). When you are done answering/skipping the questions a new file should appear. Opening this file will show something like this:

    -----BEGIN CERTIFICATE-----
    MIIDCzCCAfOgAwIBAgIJAISqykGz5pALMA0GCSqGSIb3DQEBCwUAMBwxGjAYBgkq
    hkiG9w0BCQEWC3VrYUB1a2EudWthMB4XDTE1MDQwOTEwNTkyMFoXDTE2MDQwODEw
    …A ton of lines…………..
    XCOVzTKVrRijMpYLXbnrFtM5b0aOeZTw4hnv8OQQjw/BO5QmJCdHcObnpFnS57kf
    YPbW6S/BOidHtTAu1A7/
    -----END CERTIFICATE-----

Transfer the public key to your local project folder and for security reasons delete the private key from your VM. 

####Setting up Azure to be controlled by command line

This is a simple step. If you have NPM installed (Node Package Manager), all you have to do to run commands is to execute the following line

    npm install azure-cli –g

If node is not installed, download and install it then run the command above. 

Now we will need to log in to your Azure account. There are two ways to do this, where the simplest is downloading what they call a publish settings file. You can use any command line that has access to the node commands, but I would recommend powershell since that is needed for Chef and Knife. Simply execute the following command

    azure account download

A browser window will open and you will either start downloading the file or be asked to log in. When the file is downloaded, move it to your project folder. The next command will log you in to your account. 

    azure account import path/to/file/you/downloaded.publishsettings

A simple test to see if you are logged in is to execute

    azure vm list

You should see a list of all the virtual machines that you have created. 

####Creating your first server

Creating a VM through command line craves a few things. You need a server name, the image to run, a username, allowing ssh connections, the actual public key and a location. Microsofts tutorial also includes the –r flag which adds RDP connection (not sure if that is necessary). The next line will create a server for you, and will also ask for a password to connect to the server. It must include capital, non-capital letters, a symbol and a number. It must also be longer than 8 characters. 

    azure vm create serverName b39f27a8b8c64d52b05eac6a62ebad85__Ubuntu-14_04_2_LTS-amd64-server-20150309-en-us-30GB userName -e -t publicKey -l "North Europe" –r

After a few minutes your server will be up and running. Use knife bootstrap for the initial chef connection (as shown in How to: Chef). Now Chef and Circle CI should update your server for you. 

>If you bootstrap the server before it is ready to receive connections, chef will not allow you to connect to it as the name is already taken so be sure that the server is running and ready for connections.

####Doing this automatically

To make this process even more automatic, we can create a powershell script that will set up the server and bootstrap it for the first time. After running the script, Chef and Circle CI will keep track of the server. 

    Param(
        [string]$name
    )
    $dnsName = "$name.cloudapp.net"
    $sshName = "userName@$dnsName"
    $json = '{\"public_hostname\":\"'+$dnsName+'\"}'
    
    azure vm create $name b39f27a8b8c64d52b05eac6a62ebad85__Ubuntu-14_04_2_LTS-amd64-server-20150309-en-us-30GB userName -e –t publicKey -l "North Europe" –r

This is the initial script. It will take one argument, the server name, and create the server. Remember to change username in the sshName variable and after the image name. Next we will check the connection as to not make chef ignore the request to bootstrap (name taken). 

    do {
        Start-Sleep -s 10
        $connection = New-Object System.Net.Sockets.TcpClient($dnsName, 22)
    }until($connection.Connected)

Since we are writing a powershell script, we have access to .NET. Here we are trying to get a connection with the server. Once there is a connection, the loop will end. 

    do{
    knife bootstrap $dnsName -x userName --sudo -i privateKey -j $json --run-list "role[app]" --node-name $name
    }while($LastExitCode -ne 0)

Here we are bootstrapping the server. Remember to change the username and private key. This is in a loop as the initial connection installs chef and docker and the connection might time out before pulling the docker image. It should not be an infinite loop, but modifications can be made. 

The last step is opening a port (endpoint).

    azure vm endpoint create $name 80 80

That is all that is needed for the script. Save it and run it in powershell like this

    .\filename.ps1 serverName

If you get an error stating that you are not allowed to run scripts in powershell, this simple command will allow it

    Set-ExecutionPolicy RemoteSigned -Scope CurrentUser

You can find documentation about it here: https://technet.microsoft.com/library/hh847748.aspx (last visited 13.04.2015)

That is all that is needed to create a server automatically. 

