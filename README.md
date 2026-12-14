<h1>Overview: Lab 9 RSOP, Group Policy, Task Manager, and Disable Logoff</h1>

This part of the lab we will focuse on configuring **Group Policy**, using **RSOP (Resultant Set of Policy)**, managing **Task Manager** settings, and implementing a configuration to **disable logoff** in a Windows environment. 

<h2>Objectives</h2>

we will learn how to enforce specific policies across machines in a domain, monitor the effective policies using RSOP reports, and control system settings like logoff behavior and Task Manager access. 


<h2>Documentation</h2>

First, let's start by disabling Task Manager.

To do this, open **Server Manager** on your Windows Server 2022 account. Then, select **Tools** and click on **Group Policy Management**. In the Group Policy Management console, select **Group Policy Objects** under the **Harrache.com** domain. From here, we can configure the Group Policy to disable Task Manager.



1. <p align="center">
   <img src="media-lab9/1.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Next, right-click on Group Policy Objects and select New. Name the new policy "Task Manager". After creating it, select the Task Manager policy under Group Policy Objects. Then, go to the Delegations tab and select Add. Add Bob to grant him the necessary permissions for this policy.

2. <p align="center">
   <img src="media-lab9/2.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Right-click on Task Manager, select Edit, then go to User Configuration → Administrative Templates → System. Next, select Ctrl+Alt+Del Options.

3. <p align="center">
   <img src="media-lab9/3.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Here we will enable “Remove Change Password” and “Remove Task Manager”

4. <p align="center">
   <img src="media-lab9/4.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Then back on the Group Policy Management, grab the “Task Manager” and move it to “HR”. Select “Yes”

5. <p align="center">
   <img src="media-lab9/5.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Select “Enforced” by right-clicking on it.

6. <p align="center">
   <img src="media-lab9/6.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Now, on Bob's account on Desktop1, open CMD and type the command gpupdate /force. This will immediately refresh the Group Policy settings for both the computer and user accounts.


7. <p align="center">
   <img src="media-lab9/7.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

After updating the Group Policy on Bob's computer, right-click on the windows logo, and open Task Manager youll get a error message.

8. <p align="center">
   <img src="media-lab9/8.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

To check which group policies have been applied to Bob's computer, open the command line and type gpresult /r. This will display the results of the Group Policy settings for both the computer and user accounts.

9. <p align="center">
   <img src="media-lab9/9.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


If you run Command Prompt as Administrator and then type taskmgr, Task Manager should open, as administrative privileges can bypass the policy restrictions applied to regular users.


10. <p align="center">
   <img src="media-lab9/10.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

To generate a Group Policy report, go to Group Policy Management, right-click on Group Policy Results, and select Group Policy Results Wizard.... This will guide you through the process of generating a detailed report on the applied Group Policy settings.

11. <p align="center">
   <img src="media-lab9/11.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Click Next, then select Another Computer and click Browse. Type in Desktop2 and select it, then click Next to proceed with generating the Group Policy report for that computer.


12. <p align="center">
   <img src="media-lab9/12.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>


Select Hqrrqche\Bob, click Next, and then click Finish. This will generate a report for Bob's Group Policy settings.
If you select the Details tab at the top of the report, it will display all of the policies that have been applied to Bob's account, giving you a detailed view of the Group Policy settings.



13. <p align="center">
   <img src="media-lab9/13.png" height="80%" width="80%" alt="Disk Sanitization Steps 1"/>
   <br />
   <br />
</p>

Congratulations! We have successfully leveraged RSOP commands, explored Group Policy settings, utilized Task Manager, disabled logoff functionality, removed the ability to change passwords, and restricted access to Task Manager.


 👉 [Next Lab 10 : Installing and Deploying Software with PDQ]()
