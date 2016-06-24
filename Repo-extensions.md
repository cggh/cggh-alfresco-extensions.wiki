##java

### org.cggh.action

Actions to manage LDAP groups

### /org_cggh_module_cms/src/main/java/org/cggh/repo/jscript/app/CustomUsernamePropertyDecorator.java

Used so that there is not an error if somebody attempts to view the details of a user (e.g. last updated by) that they don't have permission to see - breaks badly otherwise
Defined in /org_cggh_module_cms/src/main/amp/config/alfresco/module/org_cggh_module_cms/context/bootstrap-context.xml

### /org_cggh_module_cms/src/main/java/org/cggh/repo/preference/PatchedPreferenceService.java

Again to do with permissions around user details - possibly no longer needed

### /org_cggh_module_cms/src/main/java/org/cggh/repo/security/permissions/impl/acegi/CustomACLEntryAfterInvocationProvider.java

Used to restrict access so that it is only possible to see other people who are members of the same site(s) as you definitions in /org_cggh_module_cms/src/main/amp/config/alfresco/module/org_cggh_module_cms/context/public-services-security-context.xml

### /org_cggh_module_cms/src/main/amp/config/alfresco/extension/templates/webscripts/org/cggh/collaborations

Definition of the service used to return details of collaborations

### /org_cggh_module_cms/src/main/amp/config/alfresco/module/org_cggh_module_cms/context/actions-context.xml

Definitions related to the LDAP actions

### /org_cggh_module_cms/src/main/amp/config/alfresco/module/org_cggh_module_cms/context/bootstrap-context.xml

CustomUsernameProperty definition

### /org_cggh_module_cms/src/main/amp/config/alfresco/module/org_cggh_module_cms/context/public-services-security-context.xml

Change the security definitions so that:
* Only administrators can create and delete sites
* Users can only see other users who are members of the same site(s) unless they are admins or members of the group peopleFinders

### /org_cggh_module_cms/src/main/amp/config/alfresco/module/org_cggh_module_cms/context/scheduled-action-services-context.xml

Run /app:company_home/app:dictionary/app:scripts/cm:cron-ldap-manage-user.js every 30 minutes

### /org_cggh_module_cms/src/main/amp/config/alfresco/module/org_cggh_module_cms/context/service-context.xml

More patching of the user preference service

### /org_cggh_module_cms/src/main/amp/config/alfresco/module/org_cggh_module_cms/messages/model-messages.properties

Properties associated with these customizations

### /org_cggh_module_cms/src/main/amp/config/alfresco/module/org_cggh_module_cms/model/content-model.xml

cggh custom content model - for collaborations

### /org_cggh_module_cms/src/main/amp/config/alfresco/module/org_cggh_module_cms/module-context.xml

Import other context files
