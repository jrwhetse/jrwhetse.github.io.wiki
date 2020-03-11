## [DRAFT PROPOSAL]

### Overview

The MHV Continuous Delivery approach is based on automating, to the extent possible, the processes required to get a feature or fix to the system from (a) idea to (z) production deployed application component. We based our technical solution on a pattern implemented by the Kubernetes - Helm team wherein a catalog of application components can be created as configuration that is manged within a source control management (SCM) system and utilized by various technologies (e.g. Jenkins and Rancher) to synchronize the state of the application with the state of the catalog. In our case, we use a Github repository per application (i.e. National Portal, Admin Portal, and Secure Messaging Clinician) to manage the state of our environment configurations in our various test environments.

We utilize YAML based configuration files along with a custom Jenkins shared library to facilitate our CD approach. This document describes the technologies, processes and governance applied to our automated CD pipeline. The shared library approach has been implemented as a set of scripts that support continuous delivery (CD) of MHV components to existing infrastructure. The job is broken up into multiple phases. The phases of this shared automated build pipeline are described below.  

1. Enable Scheduled Maintenance Phase - This phase sets up configures a scheduled maintenance page for the application to inform users who are trying to access the site that it is unavailable due to scheduled maintenance activities. 

2. Update Service Tier Components Phase - Phase which evaluates the target services hosts systems to check to see that application deployed match the configurations identified in the catalog.yaml file. For each `weblogic` targetd component, a check is made to determine whether the version in the YAML catalog file matches the deployed version. If the versions differ in any way, the currently deployed service is undeployed, the correct version is downloaded from the Sanotype Nexus systems and then deployed to the target host system. If the deployment fails in any way, the the entire build fails and appropraite personnel are notified to identify the cause of the issues.

3. UI Tier Update Phase - Phase which evaluates the target UI component host systems to ensure that the deployed versions of MHV UI tier components are consistent with the versions listed in the YAML catalog file. In the event that the version of the component deployed differs from the catalog version, the currently deployed version is removed from the host system(s) and the correct version is deployed by first downloading the correct version from the Sanotype Nexus artifact repository and then using secure copy to upload it to the directory required by Liferay to deploy new application components.

4. Disable Scheduled Maintenance Page - Once maintenance is component, the scheduled maintenance page is removed so that user of the system are able to once again access the portal application. 

### Catalog Repository Structure + Resources

Application Catalog repositories have the following structure and include the following resources.

* .gitignore - File that Git uses to exclude certain files from the repository.
* Jenkinsfile - File that is used by Jenkins  to establish the automated build pipeline for the repository. This file currently has an external reference to a shared Jenkinsfile library that is included in the Github repository [MHV/mhv-do-jenkins-shared-pipeline](https://github.ec.va.gov/MHV/mhv-do-jenkins-shared-pipeline/tree/cd-support) in a branch called `cd-support`. The automated build pipeline that executes when this repository is updated is describe below.
* README.me - This document.
* catalog.yaml - The YAML formatted applciation catalog file. This file includes the name, target, group ID, and version of each application component, including both service and UI tier, managed in this catalog. As changes are made to this file, either through direcct manipulation or through and Pull Request and Merge process, Jenkins triggers an automated build process that ensure that the state of the target environment (e.g. INTB, SYSB, LP, PPD, PROD), reflects the state of this catalog.
* resources/tomcat-params.yaml - YAML configuration file that describes the target host systems for all UI / Liferay based components. This configuration file provides the necessary information to be able to support automated / continuous delivery of UI tier components to the target host systesm. Secure Shell and Secure Copy Unix tools are used the Jenkins automated build pipeline to perform the necessary updates to the Tomcat / Liferay target host systems. The correct host systems are identified in the tomcat-params.yaml file by the branch that is being built by the system. SSH public keys are shared with target systems to enable Jenkins to connect directly to the UI host systems. 
* resources/weblogic-params.yaml - YAML configuration file that describes the target host system for all service tier components. This configuration provides the information required to securely connect to, undeploy and deploy services to the WebLogic server host systems. We use WebLogic Scripting Tool (WLST) to connectc to the WebLogic server Administrative Console to manage the applications deployed to WebLogic. This file contains the host and port of the WLS Administrative Console for all environments that we deploy to. Each is mapped to a specific branch that is used by the automated build pipeline to look up the Admin Console information related to WLS environment that maps to the branch being processed. Credentials for connecting to the Admin Console are stored securely within the Jenkins system. Credentials are looked up at build time when required to update a component deployed to ther MHV WebLogic infrastructure.

### Shared Pipeline Related Artifacts

* mhv-do-jenkins-shared-pipeline/vars/ContinuousDelivery.groovy - Build pipeline definition file. Loads YAML configuration files from this repository in the appropriate locations and contains all of the phases required to support Continuous Delivery of application components.
* mhv-do-jenkins-shared-pipeline/src/gov/va/med/mhv/devops/Environment.groovy - Constants required for accessing system resouces.
* mhv-do-jenkins-shared-pipeline/src/gov/va/med/mhv/devops/NexusUtility.groovy - Scripts that support simplified retrieval of application artifacts from the Nexus artifact repository.
* mhv-do-jenkins-shared-pipeline/src/gov/va/med/mhv/devops/TomcatSupport.groovy - Scripts required for inspecting the currently deploy UI tier components to validate consistency with the catalog as well as script that support undeploy / deploy of updates to Tomcat systems.
* mhv-do-jenkins-shared-pipeline/src/gov/va/med/mhv/devops/WebLogicSupport.groovy - Scripts required for inspecting currently deployed applications as well as undeploying / deploying updates to applications when deployed versions differ from catalog.

### Continuous Integration Build Process

The following illustrates the Continuous Integration (CI) Build Pipeline. The MHV CI process is a multi-phased, multi-branch automated build pipeline implemented in Jenkins. This is important to understand because the CI process seeds the development version of the CD application with the latest build running in the INTB environment. The CI build, builds application components that are used in later phases of the Continuous Delivery process.

<p align="center">
   <br><br>
   <img src="https://github.com/jrwhetse/jrwhetse.github.io/tree/master/images/cd/1_ci_build_des.png"/>
   [!](https://github.com/jrwhetse/jrwhetse.github.io/tree/master/images/cd/1_ci_build_des.png)
   <br><br><strong>Figure 1: Continuous Integration Build Process with Catalog Update</strong>
   <br><br>
</p>

The build pipline phases are defined as follows.

* SCM Checkout - Get the latest version of the code from the Github repository
* Setup Build Environment - Establish Maven Docker Container and Required Build Resource (i.e. settings.xml files)
* Verify - Run a simple build process to ensure that the base build system is working
* CI Build - Compile the code
* CI Test - Run all test associated with the build
* SQ Analysis - Perform SonarQube analysis of the component codebase
* Release - Create the artifacts
* Deploy - Deploy artifacts to Nexus artifact repository and to target host systems if applicable
* Int Test - Integration test deployed components
* Catalog Updates - _**New**_ Update the application catalog to the version just created by the build to keep development environment and Application Catalog synchronized.

Once the CI process completes, the environment is available for any further manual testing required / desired by either development or quality assurance staff.

### Continuous Delivery - Development Only 

The following diagram illustrates the Continuous Delivery (CD) build pipeline that has been implemented to support automate deployment, auditing, and validation of configurations across the multiple environments where we perform various types of validation and testing. This diagram deals specifically with the development environment CD process which is currently slated for validation only.  This is a validation only CD pipeline because we expect that all deployments to deployments to the development (INTB) environment are performed by CI processes or through manually (development originated) deployments.

<p align="center">
   <br><br>
   <img src="https://github.com/jrwhetse/jrwhetse.github.io/tree/master/images/cd/2_cd_dev_des.png"/>
   <br><br><strong>Figure 2: Continuous Delivery - Development</strong>
   <br><br>
</p>


The CD process is driven by changes made to a branch in the Application Catalog Github repository. When the CD build job identifies a change, a series of automated build pipeline phases are executed by Jenkins. The phases are as follows.

* SCM Checkout - Checkout the changes to the the application catalog repository.
* Enable Maint - Enable the maintenance page so that users know that the system is being updated and that it will be temporarily unavailable for use. This will be done consistently in all environments.
* Update Srvc Tier - Update the service tier components so that they are consistent with the catalog. Regardless of whether the change is an upgrade, or a downgrade, the CD process will update the environment so that it is consistent with the catalog. Note: For the National Portal application, this includes both the Services deployed to the MHV Services WebLogic cluster as well as the PHR Manager WebLogic Cluster.
* Update UI Tier - Update the User Interface / Liferay / Tomcat components of the application so that they are consistent with the catalog. Again, updates can be an upgrade or a downgrade.
* Disable Maint - Disable the maintenance to once again allow access to the site.
* Report - Build / Publish a report to the Catalog updating the Release notes for the application.
* Audit - Indicate pass or failure based on the success of the build. In the case of a failure, manual intervention might be required to assess the cause of the audit failure. In the case of a dry run, an audit failure would indicate that the target environment is in an inconsistent state with the application catalog.

The update process for either the services or UI tiers of the application are as follows:

* Check - Check the version of the application deployed to the host environment with the application catalog file. Indicate that versions differ when they differ. Capture deployed version and catalog version for logging.
* Undeploy - In case an inconsistency is identified between host environment and application catalog, undeploy the application component and clean up anything necessary in order to have a clean systems to deploy to.
* Download - Download the version of the application component from the Nexus artifact in preparation for deployment.
* Deploy - Deploy the downloaded artifact to the target / host environment and verify.

### Continuous Delivery - Release Process

The CD release process is a Configuration Management (CM) driven activity for establishing (promoting) a release configuration and then applying that configuration to an environment through normal pull request (PR) and merge procedures using tools available to the CMs. A release configuration is a configuration that incorporates all changes requested for a future release of an application.

The following diagram illustrates the flow of events overseen during the CD Release Process.

<p align="center">
   <br><br>
   <img src="https://github.com/jrwhetse/jrwhetse.github.io/tree/master/images/cd/3_cd_rel1_des.png"/>
   <br><br><strong>Figure 3: Continuous Delivery Release Process</strong>
   <br><br>
</p>

The first step required by the Release / Configuration Manager is to create a branch within the application catalog Github repository to capture the release configuration. This branch can be based of either (a) the master branch - which reflects the currently running state in production, but more likely will be based off of (b) another release branch configuration - as we expect multiple releases to be in-flight at any point in time. 

The next step to be performed by the RM/CM is to update the versions of the components defined in the application catalog to be consistent with change requests identified by the Product Development team. Once all required component versions have been updated to align with the desired end state of the system, the release configuration is ready to be promoted to lower environment test environments.

The process for promoting a release configuration into one of the lower test environments is as follows. Create Pull Request: Create a new pull request in Github requesting the pull of the Release Configuration application catalog into the desired target environment (e.g. syst-b, lp). A pull request must have one or more approvers assigned and an owner, who should be the CM that is responsible for applying the new configuration to the environment. In the case of SYSB, we propose the approver be the QA Test Manager or a designee for the release whose approval indicates that QA is ready for the changes identified by the Release Configuration. In the case of LP, we propose the LP Test Manager or their designee be listed as the approver to coordinate the promotion of the release configuration to the capacity testing environment. Once the approver has given their approval to promote the release configuration to the correct environment, the RM/CM owner of the PR merges the changes to the application catalog via using the Github UI or alternatively git command line tools. At this point, the CD build job for the application is monitored to ensure that no issues were encountered. After the environment has been updated to the release configuration, any additional manual or automated testing required is performed. Indication of any issues or success related to the validation of the configuration is captured in the PR to ensure RM/CMs are aware of the status of the release configuration testing.

If there are are issues identified through testing, issue (defect) work item tickets are created and assigned to the appropriate product line team for resolution. Once fixes for those issues have been implemented, the release configuration is updated by the RM/CM owner of the release and a new review / approval / merge / CD / validation effort is put into by the team. Note: This should not require a new pull request be created. Changes between the source release branch and the target destination branch should be identified as a change to the initial PR - thus providing tracking for the entire request. 

If all tests in lower environments pass and it is determined that the release deployment is ready and can be deployed to pre-production and production environments, another PR request is created to pull the release configuration into the pre-production environment so that configuration validation can occur. If pre-production validation of the release configuration works as expected (passes), a final pull request for promoting the release configuration into production is created which sets the stage for the production release of the release configuration. We recommend the product owner and business owners, production line manager, contract program manager be assigned as approvers for the promotion to production environments to support governance initiatives. All release artifacts should be accessible through the release branch documentation in the application catalog Github repository. Once all approvals have been received the schedule is set for production deployment. At the time identified for the release configuration to be promoted to the production environment, the RM/CM owner of the pull request will merge the changes into the master branch of the application catalog Github repository which will trigger the CD processes to update the production environment servers. The application is then smoke tested to ensure that the system is functional and ready for users to start using again.

_**NOTE:**_ Need to be able to parameterize the disabling of the maintenance page in the case of production. We leave the maintenance page up while manual smoke testing occurs. If we can pass a flag to the CD process, then we should be able to skip the `Disable Maint` phase until we have had time to validate the application release configuration is functioning as designed. Once we hare happy with the smoketest results, we should be able to run the release build without the flag - no changes should be applied to the environment because the environment already consistent with the application catalog - to cause the maintenance page to be disabled.

In the event that either the testing of the release configuration in either the pre-production or production environments fails, the systems will be rolled back to the previous healthy state of the application configuration using git / Github tools for rolling back the application catalog to a previous version. The description of how to do that is outside of the scope of this document, but is well documented online.

In the event that there is a need to apply a patch or hotfix to an existing release _or_ we need to create a release configuration on top of another release configuration, as would be done in a typical iterative workflow, we would simply base the branch for the release configuration in the application catalog from a previous release configuration branch. This is illustrated in the following diagram with the addition of the [REL2] orange colored release branch. 

<p align="center">
   <br><br>
   <img src="hhttps://github.com/jrwhetse/jrwhetse.github.io/tree/master/images/cd/4_cd_rel_alt_des.png"/>
   <br><br><strong>Figure 4: Continuous Delivery - Alternate Scenario</strong>
   <br><br>
</p>