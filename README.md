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

11. Register PHP from within lIS
  - open the PHP manager
  - Register new PHP version

12. Reload IIS (Open IIS, Stop and Start the server)
  - -The restart button can be found on the right side of the window

13. Download and install osTicket
  - from the osTicket-Installation-Files unzip or extract the (osTicketv1.15.8)
  - after extracting the folder click on the folder and then copy the "upload" folder into "c: linetpub\wwwroot"
  - Within "c: linetpub|wwwroot", Rename "upload" to "osTicket"

14. Reload IIS as admin (Open IIS, Stop and Start the server)
  - The restart button can be found on the right side of the window

15. Launch osTicket
  - On the left hand side of IIS, Expand on the VM name -> Sites - > Default Website -> osTicket
  - click on browse *:80(http)

16. Enable extensions
  - open IIS, sites -> Default -> osTicket
  - Double-click PHP Manager
  - Click “Enable or disable an extension”
  - Enable: php_imap.dll, php_intl.dll, php_opcache.dll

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

20. Continue osTicket installation
  - Continue the osTicket installer on your browser by filling the first half of the page.

21. Download and install Heidi SQL from the osTicket-Installation-Files
  - Open Heidi SQL and create a new session
  - fill in username and password as root

22. Create new database
  - On the left side of the window, right click on "Unnamed" and click create new database and name it "osTicket".

23. Finish signing in database settings
  - Then go back to your osTicket browser and fill up the missing credentials. It should look something like this.

24. Finalize osticket installation





















     
