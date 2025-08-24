# osTicket - Prerequisites and Installation


This lab outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.

## Environments and Technologies Used

- Microsoft Axure
- Window 10 pro
- Internet Information Service (IIS)


## List of Prerequisites
- Azurre account with an active subscription.
- Created a resource group.
- Created a virtual network and subnet.
- Created a virtual machine in Azure.
- Connected to the vitual machine using remote desktop (RDP)


## osTicket Setup Steps

1. Create virtual machine in azure
   - Log in to azure portal
   - Create a new VM with window 10
       
       <img width="1164" height="232" alt="image" src="https://github.com/user-attachments/assets/df85bed0-ae6c-42fe-90de-db0ea1db73da" />

   - RDP into VM

2. Download the osTicket-Installation-Files
   - Inside VM, download osTicket installtion files
    
    <img width="653" height="159" alt="image" src="https://github.com/user-attachments/assets/01b2d361-ea82-48df-bed1-79a6a02a6875" />


3. Enable IIS with CGI
   - Go to the Control Panel and open the programs applet. Under programs, select "Turn Windows features on or off".
   - enable (internet information services) World Wide Web Services -> Application Development Features -> enable (CGI)

    <img width="400" height="370" alt="image" src="https://github.com/user-attachments/assets/98db818d-5bf8-48af-8bcd-23a2931e50eb" />
    

   - Test if the changes were applied succesfully, type 127.0.0.1 on your browser and the page below should appear.
  
     <img width="731" height="413" alt="image" src="https://github.com/user-attachments/assets/d94a6c70-8a65-4067-a5b0-3bfdc3e17ab2" />

4. Download and install PHP manager from the osTicket-Installation-Files
   
   <img width="489" height="396" alt="image" src="https://github.com/user-attachments/assets/15d51a56-9a0c-49f9-9695-debeda6a9f9c" />

5. Download and Install the Rewrite Module

  <img width="489" height="396" alt="image" src="https://github.com/user-attachments/assets/8f2de45d-8a04-4020-b2fa-c5cbaf4c0dee" />

6. Creat a directoy in the C drive
  - Go to file explorer and creat the directory C:\PHP

7. Move osTicket-Installation-Files install(php-7.3.8-nts-Win32-VC15-x86.zip) into C:\PHP
  - From osTicket-Installation-Files unzip the content into the newly created C:\PHP

    <img width="1456" height="396" alt="image" src="https://github.com/user-attachments/assets/63017a03-b95e-469a-91db-68c80cfe5051" />


8. Download and Install the (VC_redist.x86.exe)
  - install from the osTicket-Installation-Files

    <img width="507" height="243" alt="image" src="https://github.com/user-attachments/assets/1ff50e1d-1a97-46cb-bb37-393fa0dfd996" />


9. Download and install MySQL 5.5.62 (mysql-5.5.62-win32.msi)
  - install from the osTicket-Installation-Files
  - the user for this service is going to (username:root) (password:root) for my sql server

10. Launch IIS as an administrator
  - Search for IIS in the windows search bar and right click it and select open as administrator

    <img width="425" height="461" alt="image" src="https://github.com/user-attachments/assets/9f97252b-72b8-4957-b736-4cff2d1e83d6" />


11. Register PHP from within IIS
  - open the PHP manager
  - Register new PHP version

    <img width="537" height="272" alt="image" src="https://github.com/user-attachments/assets/279d4af8-fce6-471d-a14c-1127ddd5da1f" />


12. Reload IIS (Open IIS, Stop and Start the server)
  - The restart button can be found on the right side of the window
    
    <img width="206" height="272" alt="image" src="https://github.com/user-attachments/assets/73c22cda-29d6-4384-9619-ebfb59bb6fa2" />


13. Download and install osTicket
  - from the osTicket-Installation-Files unzip or extract the (osTicketv1.15.8)
  - after extracting the folder click on the folder and then copy the "upload" folder into "c: linetpub\wwwroot"
  - Within "c: linetpub|wwwroot", Rename "upload" to "osTicket"

    <img width="505" height="137" alt="image" src="https://github.com/user-attachments/assets/e5b0509a-727a-4cf2-bef4-c60eef5ab6c6" />


14. Reload IIS as admin (Open IIS, Stop and Start the server)
  - The restart button can be found on the right side of the window

15. Launch osTicket
  - On the left hand side of IIS, Expand on the VM name -> Sites - > Default Website -> osTicket
  - click on browse *:80(http)

    <img width="866" height="154" alt="image" src="https://github.com/user-attachments/assets/8be9ae24-65ae-42be-bc8e-96f42af095ae" />

    <img width="1028" height="827" alt="image" src="https://github.com/user-attachments/assets/3459db0a-26e9-43eb-af8b-986a7c738f70" />



16. Enable extensions
  - open IIS, sites -> Default -> osTicket
  - Double-click PHP Manager
  - Click “Enable or disable an extension”
  - Enable: php_imap.dll, php_intl.dll, php_opcache.dll

     <img width="400" height="405" alt="image" src="https://github.com/user-attachments/assets/51a47299-fbbb-431c-92de-d87620045437" />


17. Refresh osTicket
  - Refresh the osTicket site in your browser, some extensions will now appear active

18. Change ost-config.ph
  - Rename: ost-config.php From: C:\inetpub|wwwrootlosTicket\includelost-sampleconfig.php To: C. linetpubiwwwrootlos Ticketinclude lost-config.php
  - rename "ost-sampleconfig.ph" to "ost-config.ph"

19. Change ost-config.ph permissions
  - Change ost-config.php permissions by right clicking and selecting
  - Properties -> Security -> Advance -> Disable inheritance
  - Disable inheritance -> Remove All
  - New Permissions -> Everyone -> All
  -  go to add-> select principal-> Everyone-> click full access-> apply-> ok

     <img width="359" height="422" alt="image" src="https://github.com/user-attachments/assets/b822510d-1daf-4109-96ee-c16341d1ed7a" />


20. Continue osTicket installation
  - Continue the osTicket installer on your browser by filling the first half of the page.

    <img width="487" height="707" alt="image" src="https://github.com/user-attachments/assets/a3ef35be-d868-47e2-ac63-ebcc6887ff6c" />


21. Download and install Heidi SQL from the osTicket-Installation-Files

    <img width="591" height="459" alt="image" src="https://github.com/user-attachments/assets/ed3ff195-48a1-4586-8f32-82bf27123965" />
    

  - Open Heidi SQL and create a new session
  - fill in username and password as root

    <img width="473" height="322" alt="image" src="https://github.com/user-attachments/assets/ce082540-14d3-40c8-8222-3fbfa72b8323" />


22. Create new database
  - On the left side of the window, right click on "Unnamed" and click create new database and name it "osTicket".

    <img width="279" height="322" alt="image" src="https://github.com/user-attachments/assets/7af46144-ad4a-4ab4-9a52-cbde639a6119" />


23. Finish signing in database settings
  - Then go back to your osTicket browser and fill up the missing credentials. It should look something like this.

24. Finalize osticket installation

    <img width="830" height="649" alt="image" src="https://github.com/user-attachments/assets/06498297-9f9a-4f68-a29a-1371010e2b0a" />





















     
