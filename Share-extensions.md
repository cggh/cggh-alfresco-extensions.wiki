## java
###org.cggh.web.extensibility

Evaluator to determine site membership - used in /cggh-share-extensions/src/main/resources/alfresco/site-data/extensions/collaborationPages.xml

## resources
### /cggh-share-extensions/src/main/resources/alfresco/site-data/extensions

Define menu item changes - logout, peopleSearch, collaborationPages, hard-luck

Custom folder details for collaborations and publications

### /cggh-share-extensions/src/main/resources/alfresco/site-data/themes

Custom green theme

### /cggh-share-extensions/src/main/resources/alfresco/site-webscripts/org/cggh/alfresco/components/folder-details

Define collaboration folder details panel

### /cggh-share-extensions/src/main/resources/alfresco/site-webscripts/org/cggh/alfresco/hard-luck

Screen to be displayed if user is not a member of any site (all_site_users group - cn=siteUsers,ou=alfresco,ou=groups,dc=malariagen,dc=net in LDAP)

### /cggh-share-extensions/src/main/resources/alfresco/site-webscripts/org/cggh/alfresco/(peoplesearch|titlemenu|usermenu)

Together with /cggh-share-extensions/src/main/resources/alfresco/site-data/extensions defines top menu changes

### /cggh-share-extensions/src/main/resources/alfresco/web-extension/site-data/pages
###/cggh-share-extensions/src/main/resources/alfresco/web-extension/site-data/template-instances

Definitions for Collaboration List and Overview pages - shouldn't need to change

### /cggh-share-extensions/src/main/resources/alfresco/web-extension/site-webscripts/org/cggh/cms/components/page
### /cggh-share-extensions/src/main/resources/alfresco/web-extension/site-webscripts/org/cggh/cms/components/title
### /cggh-share-extensions/src/main/resources/alfresco/web-extension/templates/org/cggh
High level layout/title for Collaboration List and Overview pages - shouldn't need to change

### /cggh-share-extensions/src/main/resources/alfresco/web-extension/custom-slingshot-application-context.xml

Define messages and doclib evaluators for collaborations (used in share-config-custom.xml)


### /cggh-share-extensions/src/main/resources/META-INF/components/documentlibrary/cggh-collab-renderer.js

Used to customize the folder view in the Collaborations document

### /cggh-share-extensions/src/main/resources/META-INF/components/documentlibrary/email-actions.js

Not used action to email doc

### /cggh-share-extensions/src/main/resources/META-INF/components/folder-details/groups

Add details of members of Collaboration LDAP groups to page (not working?)

### /cggh-share-extensions/src/main/resources/META-INF/components/page

The actual rendering code for the Collaborations and Overview pages

### /cggh-share-extensions/src/main/resources/META-INF/components/wiki/wiki.css

Customization of wiki CSS - primarily links and list items


### /cggh-share-extensions/src/main/resources/META-INF/share-config-custom.xml

### /cggh-share-extensions/src/main/resources/org/springframework/extensions/surf/spring-surf-extensibility-context.xml

Definition of custom evaluators