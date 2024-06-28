This is the the technical blue print of the project.

It has 3 main features.
* Setting Vault
* Deployment Manager
* Comparison Manager

User and Acess Keys are indirect modules.

## Users ##
* There are two roles: admin and regular user
* Admin can change all settings, adding hierarcihes, changing setting etc
* Regular users can create/delete branches create instructions to them, run the instructions which they have permission for.
* Bot users cannot login but only use api
* Bot or human users can have access keys for api.
* Human users use their access keys to access api through CLI, this will provide easier integration with Git.

## Setting Vault ## 
* We need a hierarchical system. 
* There will be groups and apps in the hierarchy.
* Groups can have sub groups.
* Apps cannot have sub items.
* Apps have settings.
* Groups don't have settings.
* Apps can have access keys can only read their app settings.
* Setting Vault has an API to expose settings.
* Admin can export/import hierarchy with keys or keys-values.
* While importing default behaviour is to read hierarchies as readonly.

## Deployment ##
* Deployment will be done via "deployment instructions".
* For the begining deployment instructions will be only SET and DELETE
* Deployment instructions will be created under branches.
* Instructions will be applied hierarchy based or all at once if hierarchy path is not provided.
* Users can create instructions for any hierarchy path, but only can apply paths they have permission for.


## Comparison ##
* Comparison can be done between apps and apps
* Comparison can be done as key or key-value
* The system will be capable of to create deployment instructions to synch settings which are choosen.

