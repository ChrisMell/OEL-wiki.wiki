### Pre-requisites:

Java 11 SDK installed

Maven installed

‘JAVA_HOME’ environment variable set

‘Path’ environment variable set

‘MAVEN_HOME’ environment variable set

An existing Git repository with SSH authentication

### Installing Jenkins:
Navigate to the Jenkins website: https://jenkins.io
 
![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins1.png?token=AUSA5EYEMW2QRGGDOZ63SHDBLS2RC)


Download the latest STABLE (LTS) version for your specific operating system.
 
![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins2.png?token=AUSA5E5DRVI6IT3M42NHMITBLS2XA)



Chose a location to which you will unzip the downloaded file’s contents: Jenkins.msi.
Double-click Jenkins.msi to begin the installation; chose your directory locations as appropriate.

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins3.png?token=AUSA5E6QZO4DCGYIQQPCNATBLS23M)

 
Click ‘Finish’ in the Jenkins installer, and it will automatically launch your browser at the address: localhost:8080. 
note: the page may not appear to load at first, but after some minutes, the Jenkins setup page should present the message: “Please wait while Jenkins is getting ready to work…”
After some time, the ‘Unlock Jenkins’ page should appear. Enter the Administrator password, found at the path on your PC, indicated on this page (example: “F:\Program Failes\Jenkins\secrets\initialAdminPassword”). 

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins4.png?token=AUSA5E6HM3NBIRH5F4E2WJTBLS26O)


 
Click ‘Continue’, then click ‘Select plugins to install’

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins5.png?token=AUSA5E3D26FLJJ624TWJX2LBLS3B4)

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins6.png?token=AUSA5E7F4ECCLWO4AOLJHQLBLS3IW)

 
 
Ensure the following plugins are installed:
	Pipeline,
	GitHub Branch Source,
Pipeline: GitHub Groovy Libraries,
Pipeline: Stage View,
Git,
SSH Slaves,
LDAP,
Email Extension,
Serenity.

Click ‘install’.
Note: if any of the above plugins are not installed, search for them in the field at the top of the page,  click the checkbox next to them to select the plugin, and THEN click install.

After installing the plugins, the user is taken to the next page, where the ‘First Admin User’ is created.
Enter information of your choosing into the requisite fields, and click ‘save and continue’

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins7.png?token=AUSA5E4K6KOLMEFEENL4XVDBLS3KU)


 
The next page consists of the ‘Instance Configuration’ where the user may edit the Jenkins URL. 
If running on a local machine, and port 8080 has no conflicts, the URL may be left at: http://localhost:8080. Otherwise, you can change the port in the url to one that suits your configuration.

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins8.png?token=AUSA5EZNY3GM4HD3Q626SR3BLS5ZU)

 
Click ‘Save and Finish.’

Now click on ‘Start using Jenkins’ to arrive at your Jenkins dashboard.

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins9.png?token=AUSA5E4SKRYM65BMK33HBYTBLS6AQ)

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins10.png?token=AUSA5E4YMXAXKKUBDMM57ODBLS6DE)

 
 
Note: this Jenkins dashboard and related pages will be accessible as long as the Jenkins instance (from the Jenkins.war file) continues to run. Upon stopping the instance, the Jenkins web app/dashboard will no longer be available. 
To start the instance again: navigate to the location of the Jenkins.war file, in explorer, open CMD, and enter the following command: 
java -jar Jenkins.war

### Configuring Jenkins SSH Credentials:
Note: a separate set of SSH credentials must be generated for Jenkins to use, to gain access to the Git repository.

Please refer to the following resource:
https://www.geeksforgeeks.org/jenkins-and-git-integration-using-ssh-key/

### Creating and Configuring a Jenkins Job:
Click on ‘New Item,’ in the side panel, to create a new Jenkins job. 
Then select ‘Pipeline’ from the menu of item types and click ‘OK’ 

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins11.png?token=AUSA5E6H6J5VPDPQET37HZTBLS6IY)


The next page that appears should be the job configuration page 

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins12.png?token=AUSA5E6PJSL5YMIO2JIJPULBLS6KM) 


Make the following changes:
Enter a description.
Click checkbox for ‘GitHub project’, and enter the SSH url. 
Note: you can obtain your SSH url from your Git repository webpage. Press the ‘Code’ button, and copy the url listed under the SSH tab.

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins13.png?token=AUSA5E3GE5JFGQNWNU43EALBLS6PU)
 

Back in the ‘Pipeline’ section, on the Jenkins job configuration page:

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins14.png?token=AUSA5E6DWXYYWEP6LFRKXJ3BLS6SG)
 
 
For the ‘Definition’ field, select ‘Pipeline script from SCM’
 
Note: this option will communicate to Jenkins your intention to use a Jenkins file, as your execution script, for your CI/CD pipeline (to be created later). 

For the ‘SCM’ field, select ‘Git’
Enter the SSH url, previously obtained from your Git repository page, into the ‘Repository URL’ field.
Then select the credentials that you created, when you integrated Jenkins with git using a newly generated SSH key.
Note: if no option for credentials is available, click the ‘Add’ button to create a set of credentials to use with the SSH Git url. Enter the following information: username (email associated with your SSH key), the private key generated by the ssh-keygen command (found in .ssh folder); no need to enter ‘ID’ or ‘passphrase.’ 

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins15.png?token=AUSA5EYS2JDY5WG5I27GSILBLS62M)


 
 If no SSH key has been previously created, please refer to https://www.geeksforgeeks.org/jenkins-and-git-integration-using-ssh-key/ to generate an SSH key for use by Jenkins, in accessing your git repository. 

Under the ‘Branches to build,’ in the ‘Branch Specifier’ field, enter the name of the Git repository branch from which to execute your tests. 
Example:  */Maurice-i5-touchups

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins16.png?token=AUSA5E5SIJWKVC3V6C4BSL3BLS7GC)


 
Leave ‘Git executable’ and ‘Repository Browser’ as defaults.

For the ‘Script Path’ field, enter the name of the Jenkins file that will contain the script that Jenkins will use to build its job and execute the test suites.
Example: Jenkinsfile
Note: Entering only the name of the file will indicate that the Jenkins file is found at the root of your project directory. You may enter a path of your choosing, if you prefer to place the file at a different location, within the Project directory.

Click ‘Save’ to create the Jenkins Job.
Your Dashboard should now have a job listed in the main view port.

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins17.png?token=AUSA5E7CSMJVMSBPGB7LXHTBLS7KA)


### Create the Jenkins File:
Open your IDE, right-click on your project root, and create a new file; name the file according to what you entered in the ‘Script Path’ field, when you created the Jenkins Job.

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins18.png?token=AUSA5E756ELRK5N7S7C7LC3BLS7PC)
  

Your Jenkins file should then appear in the determined location (in this case, it is root):

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins19.png?token=AUSA5E36IW44BOEDUOHGKGLBLS7S2)


 
Open the file, and enter the following code:

`#!/usr/bin/env groovy`

`pipeline {`
    `agent any //{ docker 'maven:3.8.1-adoptopenjdk-11' } // <-- If a specific agent is desired, use this syntax.`
    `stages {`

         stage('Build') {
            steps {
           //Maven goals: (change -Dit.test to whatever iteration is desired)
                bat "mvn verify -Dit.test=Iteration5 -Denvironment=all -Dwebdriver.driver=chrome"
                bat "mvn verify -Dit.test=Iteration5 -Denvironment=all -Dwebdriver.driver=edge"
                bat "mvn verify -Dit.test=Iteration5 -Denvironment=all -Dwebdriver.driver=firefox"
               }
             }
         stage('Package') {
            steps {
               // Run the maven package

               bat "mvn package"
                   }
                  }
    }
`}`


Note: the build stage contains three maven goals, set to run the same test suite; each one in a different browser.

Commit and Push the newly-created Jenkins file, to the remote branch (the same one specified in the ‘Branch Specifier’ field, when creating the Jenkins Job), in the Git repository.
You can verify that the Jenkins file has been pushed by navigating to the branch page, and finding the file listed among the others, in the root of the branch repository, in Git. 

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins20.png?token=AUSA5EZEIUMI6OZZYULOYJLBLS7XS)


### Running the Jenkins Job:
Ensure that the latest code has been pushed to the repository from which Jenkins will execute the tests.
Log back into Jenkins and arrive at the dashboard.
Hover over the Jenkins Job until a downward arrow appears on the right of it.
Click the arrow to a reveal a dropdown menu.
From the dropdown menu, select the ‘Build Now’ option.

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins21.png?token=AUSA5E5223UJARNZXBOIF7TBLS72G)



Upon initiating the build, the Jenkins job will pull all of the code from the Git repository that you have configured it to use, create a workspace of its own, and then execute the maven goals specified in the Jenkins file.
Once complete, the job should issue a report, and indicate its status in the dashboard.
You can view the job’s progress in real time, by hovering over the running job, in the bottom left of the Jenkins page, and selecting from the dropdown that appears, the ‘Console Output’ option.

![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins22.png?token=AUSA5E6L7NLI76DTE7JPOY3BLS76Y)



The console output presents all information related to the job’s progress, at every stage of the pipeline, as described by the script in the Jenkins file. Successfully completing the abovementioned steps should result in the following output:
 
![](https://raw.githubusercontent.com/donovanolivarez-ey/oelTAF/dev-updates/src/main/images/jenkinsSetup/jenkins23.png?token=AUSA5EYV5C4B7OO77ZRBZFLBLS776)