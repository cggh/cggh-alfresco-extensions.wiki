1.6.2

Fix for wiki and discussion items edited by somebody who is no longer a site member
Add workflows based around the sample status report

1.6.1

Load avatar(user picture) from LDAP for consistency with the website  
Authenticate using mail address in LDAP instead of Alfresco username for better SSO e.g. for Office integration,IMAP mail folders

Published Article now available as an aspect
  * Auto fill publication details e.g. enter the DOI, then PMID and citation text are auto populated

Update alfresco-discusions (https://github.com/malariagen/alfresco-discussions)
  * Support for attachments in incoming mail
  * Provide a link between attachments/files mentioned in discussions and the discussion
  * Fix incoming mail from secondary address (Use "Company Details email" in the profile) e.g. if using gmail for work email

Improved viewing of emails (https://github.com/deas/contentreich-eml)

1.6.0

Upgrade to [version 5.1](https://community.alfresco.com/docs/DOC-6280-alfresco-community-edition-51)  
[Microsoft Office integration](http://docs.alfresco.com/aos/concepts/aos-user.html)  
Fix Office document preview  
Collaboration menu showing in header now controlled via a group instead of site membership (simplifies code)  
Fix documentlibrary for Collaborations (Studies)  
Fix location of properties on Collaboration(Study) folder details page  
Fix page shown to non site user  
Enhance searching on Collaboration(Study) related info mostly for use with [Smart Folders](http://docs.alfresco.com/community/concepts/sf-intro.html)  
Exclude pwmTestUser from Collaborations info  

Technical/Admin
  * Upgrade to SDK 3
  * Update javascript console module
  * Use share-site-creators module instead of custom code (now SITE_CREATORS group)
  * Include Order of the Bee support tools (https://github.com/OrderOfTheBee/ootbee-support-tools)
  * Refactoring into more focused modules
