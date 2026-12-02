# Azure
Identity Access Management 

1. Identity Access Management 
Created fictional employee accounts in Microsoft Entra ID to simulate users with different responsibilities within an organization.

The accounts created include:

• Jasmine Johnson

• Matthew Smith

• Tasha Moore

<img width="1428" height="607" alt="image" src="https://github.com/user-attachments/assets/3114d44a-2d56-4d62-af9f-9b0cab7d26cd" />

____________________________________________________________________________________________________________________________________________________________

2. Least Privilege RBAC
 
   Assigned Azure roles based on each user's job responsbilities:
   
   • Jasmine - Reader
   
   • Matthew - Role Based Access Control Administrator
   
   • Tasha - Contributer
   
This provided least privilege by ensuring users only received the permissions necessary to perform their job responsibilities.


   <img width="816" height="300" alt="image" src="https://github.com/user-attachments/assets/fc269f00-f55f-487f-99b1-d0a275c0fcd0" />
   
____________________________________________________________________________________________________________________________________________________________

   3. Security Role Assignment
      
 Jasmine is assigned the Security Operator role within the account. This role allows her to monitor and manage security events while limiting access to administrative functions that are not required for her responsibilities.

 <img width="1456" height="466" alt="image" src="https://github.com/user-attachments/assets/a5b35192-2dd0-4dcc-b258-49d89e020129" />


____________________________________________________________________________________________________________________________________________________________


4. Azure Windows Server Deployment
   
* Deployed a Windows Server virtual machine in Microsoft Azure. It will function as the security monitoring portion of the lab.

* Name the Virtual Machine. I named it Windowslabserver

The server was used to onboard, attack simulation, security monitoring and investigation.

   <img width="1887" height="742" alt="image" src="https://github.com/user-attachments/assets/1677c084-9e52-4c15-9e5a-8860ddcb6585" />

   5. Microsoft Defender for Endpoint Onboarding

      Successfully verified that Microsoft Defender for Endpoint was running on the Windows Server.
      
      Utlilized PowerShell to confirm the Advanced Threat Protection service was running and that the onboarding process was established.
      
 <img width="1352" height="755" alt="image" src="https://github.com/user-attachments/assets/d92bb702-6bcc-42a4-8246-2831ce5ccd2e" />


What I Learned
- Gained hands-on experience creating and managing user accounts in Microsoft Entra ID to simulate employee identities within an organization.
- Learned how Role-Based Access Control (RBAC) assigns permissions based on job responsibilities and supports the principle of least privilege.
- Developed a better understanding of Azure built-in roles, including Reader, Contributor, Role-Based Access Control Administrator, and Security Operator.
- Learned how security-specific roles can provide users with the permissions needed to monitor and manage security events without granting unnecessary administrative access.
- Gained experience deploying a Windows Server virtual machine in Azure to serve as an environment for security monitoring and testing.
- Learned how to verify Microsoft Defender for Endpoint onboarding and check the Advanced Threat Protection service status using PowerShell.
- Strengthened my understanding of how identity management, access permissions, endpoint protection, and security monitoring work together to protect an organization's cloud environment.

  
Key Takeaway: This lab helped me understand how IAM and endpoint security work together in a cloud environment. I gained practical exposure to managing user identities, assigning role-based permissions, applying least privilege, deploying a Windows Server, and verifying endpoint protection through Microsoft Defender.




 
   

