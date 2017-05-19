ICOM specification defines a class called Entity which is the super class of any class that supports a persistent identifier, a change token for optimistic locking, and an access control list. The object identifier and change token are annotated, respectively, by “javax.persistence.Id” and “javax.persistence.Version,” matching the ICOM concept of Entity with the JPA concept of Entity. ICOM Entity has another fundamental dimension for access control list, which together with JPA Id and Version, defines a unit of persistent information for concurrency and access control. The generation of object identifiers is implementation dependent; however, ICOM recommends that the object identifiers should be globally unique to support permanent references to the entities that may migrate amongst interoperable ICOM repositories. An object identifier is read only (immutable) once it is assigned and should never be duplicated or re-used for more than one object. The UML diagram in Figure 2 depicts the Entity class, properties, and cardinality of the properties. Entity’s properties include name, created by, creation date, last modified by, last modification date, owner, parent, attached markers, category applications, tag applications, and access control list.

![](https://github.com/ericschan/open-icom/blob/master/figures/Entity.jpg)

Figure 2 UML Class Diagram for Entity

Here we explain the usage of each of the properties of Entity shown in Figure 2. ICOM relies on object identifier for persistent identification of an entity and allows the name string of the entity as an optional property. The actor who creates an entity is represented by the created by attribute. The created by and creation date attributes are set by the system and cannot be changed once they are set, hence created by and creation date are read-only attributes for applications. The last modified by and last modification date attributes can be updated by applications although ordinarily these attributes should be set by the system. The owner of an entity can be either a single actor or a group of actors. The parent of an entity can be a container, an extent, or a parental entity. The attached markers attribute of an entity represents the category and tag metadata entities associated with the entity. The category applications or tag applications attributes of an entity represent the instances of associations between categories or tags with the entity. These two attributes can also represent the multiple instances of associations between a category or tag with an entity, for example when different users apply the same tag on an entity, each instance is represented by a different tag application. Access control list of entity provides fine grained access control policy at individual entity level.

An access control list (ACL) is an object attached to an entity to specify a list of permissions to access the entity. See Figure 3. The subject of an access control entry is an Accessor, which includes Group and Actor.

![](https://github.com/ericschan/open-icom/blob/master/figures/ACL.jpg)

Figure 3 UML Class Diagram of Access Control List.

The UML class diagram in Figure 4 depicts the top level classes of ICOM. The five subclasses of Entity, namely Relationship, EntityDefinition, Scope, Subject, and Artifact, inherit the properties from Entity. Of these five subclasses, Relationship and EntityDefinition are metadata concepts. Scope, Subject, and Artifact represent the forking of three major branches of ICOM. 

![](https://github.com/ericschan/open-icom/blob/master/figures/Main_Branch.jpg)

Figure 4 Top-level Subclasses for Entity.

Parental, Extent, and Container are mixin classes depicted as Java interfaces in Figure 4. The parental concept avoids overloading two aspects of parent-child relationship on Extent or Container. There are a few classes in ICOM that are Parental but not Extent or Container. A unified message can be a parent of an attachment, such as a forwarded message, replied to message, or document. Similarly, a document can be a parent of parts of the document. A parent-child relationship between a unified message and its attachments is different from a parent-child relation between an extent or container and its elements: the elements of an extent or container can have their own ACLs to override the ACL of the extent or container; on the other hand, attachments in the unified message always share the same ACL with the parent message, such that if a user can read the message, he or she can also read the attachments in the message. UnifiedMessage and Document are defined as Parental instead of Extent or Container. Actor, which can be a parent of user credential’s principals, pseudonyms, avatars, etc., is also defined as Parental. Community is defined as Extent while Space and Folder are defined as Container. See Figure 5.

![](https://github.com/ericschan/open-icom/blob/master/figures/Extent.png)

Figure 5 Parental, Extent, and Container Interfaces

The three major branches of ICOM Entity are described below.

## Scope Branch

Scope includes Community and Space as shown in Figure 6.

![](https://github.com/ericschan/open-icom/blob/master/figures/Scope%20Branch.jpg)

Figure 6 Scope Branch.

Scope: A scope is an extent of a role assignment such that the privileges of the role are applicable only for operations on the entities in the scope. A scope contains role definitions, roles, and groups. A scope is relationship bondable so has a property for a set of relationships of a scope. See Figure 7.

![](https://github.com/ericschan/open-icom/blob/master/figures/Scope.jpg)

Figure 7 UML Class Diagram for Scope.

Community: A community is a scope that contains sub-communities, spaces, actors, groups, roles, and role definitions. See Figure 8. It is implementation-dependent whether or not a space in a community can include participating actors who are not members of a parent community or ancestor communities.

![](https://github.com/ericschan/open-icom/blob/master/figures/Community.jpg)

Figure 8 UML Class Diagram for Community.

Space: A space is a scope that defines a durable context and place for actors to work or collaborate. A space contains space items, which include sub-containers such as inbox, calendar, task list, conference, chat room,  library, to name a few. See Figure 9.
 
![](https://github.com/ericschan/open-icom/blob/master/figures/Space.jpg)

Figure 9 UML Class Diagram for Space.

## Subject Branch

Subject branch includes Role, Group, and Actor as shown in Figure 10.

![](https://github.com/ericschan/open-icom/blob/master/figures/Subject%20Branch.jpg)

Figure 10 Subject Branch.

Subject: A subject is an entity who can have rights to perform actions on entities. Subject is relationship bondable so has a property for a set of relationships of a subject. Subject can have an extensible list of properties. See Figure 11.

![](https://github.com/ericschan/open-icom/blob/master/figures/Subject.jpg)

Figure 11 UML Class Diagram for Subject.

Role: A role assigns a named set of privileges to a set of accessors for operations within an assigned scope. A role definition associated with a role represents a named set of privileges. See Figure 12. The role definitions can be carefully designed with minimal sets of privileges needed to perform specific tasks. These role definitions can be created in the higher-level scopes to be used in assigning roles at the lower-level scopes. This practice promotes the principle of least privileges and uniformity of roles across spaces of a community. The role definitions can be part of the templates for creating new project spaces. For example, an implementation can supply a role definition for minimal privileges needed to coordinate the memberships of a project space. This role definition can be used to assign space coordinator role to any new project space. The privileges assigned by the role are applicable only for operations on entities in an assigned scope. A role is listed as a member of one or more communities or spaces.

![](https://github.com/ericschan/open-icom/blob/master/figures/Role.jpg)

Figure 12 UML Class Diagram for Role.

Group: A group is a named set of actors that can be assigned to a role, assigned as a subject in an access control list, and used as a buddy list, email distribution list, or participant list in collaboration activities. A group’s properties include member actors, member groups, assigned groups, assigned roles, assigned scopes, addresses, and primary address. A group is listed as a member of one or more roles, communities, or spaces. It is addressable and can be an owner of one or more entities. See Figure 13.

Actor: An actor can act on entities according to the access rights that are derived from assigned roles and access control lists where it appears as a subject. An actor’s properties include assigned groups, assigned roles, assigned communities, addresses, and primary address. An actor is listed as a member of one or more groups, roles, or communities. It is addressable and can be an owner of one or more entities. See Figure 13.

![](https://github.com/ericschan/open-icom/blob/master/figures/Group_and_Actor.jpg)

Figure 13 UML Class Diagram for Group and Actor.

The classes in Scope and Subject branches, including Community, Space, Role, Group, and Actor, are components for representing the Directory and Membership constructs as described below.

Directory: A directory is hierarchical classified listings of Role, Group, and Actor for administration, search and indexing, and uniform reference. ICOM model for hierarchy of communities represents the directory features similar to LDAP schema. A community’s properties for roles, groups, member groups, actors, and member actors list the resources as directory entries. A space also has properties for roles, groups, and member groups. Discretionary access control (DAC) and role-based access control (RBAC) policies are defined in terms of the subjects from the directory (see Figures 3 and 13). 

Membership: A membership in a community or space is represented by access control policies in the nested scopes of communities, spaces, and space items (space items are sub-containers in a space). The properties such as member groups and member actors are for indexing only while access control lists and roles define the operational aspects of membership. As a hypothetical example, let’s define a “viewer” membership in a project to mean that an individual can view the artifacts and post discussions to the forums in the project space, but may not update artifacts in the space. We further define “participant” membership for active participants who may update any artifact in the space. The UML collaboration diagram in Figure 14 shows how such membership constructs can be configured by access control model. The "participant" and "viewer" groups in conjunction with the access control policy serve as the template for this hypothetical membership construct.

![](https://github.com/ericschan/open-icom/blob/master/figures/elipse.png)

Figure 14 A Hypothetical Membership Construct.

Once the membership scheme is defined, the users can be added to one of the membership groups. In the configuration in Figure 14, both userA and userB are members of the project space. UserA is a member of the group which has read/write access to the whole space and so can actively participate in the project space. UserB is a viewing member who has read/write access in the forum but only read access in the space. Thus userB is a viewer who may only post discussions in the forum. The "participants" and "viewers" groups can be created in the project space if they are used only for this project space.

The following code snippet describes how to create a community and add a user to the community. Role definitions are usually created in the community to provide uniform role assignments across the spaces of the community. The JPA framework can sort the entities in the transaction by the dependency of the entities to avoid referential constraint violations when it creates the entities one by one in the collaboration services. 

The code examples also illustrate the cascade persist mechanism in action. We have declared JPA CascadeType.PERSIST annotation on the parent-to-child containment properties of Community, Space, and other parental classes. When a new community object is created under an organization, the community becomes persistent without requiring an explicit call to EntityManager.persist() method because the parent organization is persistent. Similarly when user, group, role, role definition, and space objects are created in the community, these objects become persistent. This is one of the features that makes JPA programming model seamless.

```java

`SessionContext ctx;`
`Community organization;`
`Owner owner;`
`…`

`Date dt = new Date();`
`Community community = new Community(organization, dt);`
`community.setName("ICOM Community");`
`community.setOwner(owner);`
`community.setDescription("A developer community for ICOM");`

`User user = new User(community, dt);`
`user.setName("Eric");`
`user.setFamilyName("Chan");`

`EntityAddress address1 = new EntityAddress();`
`URI emailAddress1 = new URI("mailto:" + "eric.s.chan" + "@" + "oracle.com");`
`address1.setAddress(emailAddress1);`
`address1.setAddressType("BUSINESS_1");`
`user.addAddress(address1);`

`EntityAddress address2 = new EntityAddress();`
`URI emailAddress2 = new URI("mailto:" + "eschan" + "@" + "acm.org");`
`address2.setAddress(emailAddress2);`
`address2.setAddressType("BUSINESS_2");`
`user.addAddress(address2);`

`EntityAddress address3 = new EntityAddress();`
`URI emailAddress3 = new URI("mailto:" + "eric.s.chan" + "@" + "oracle.com");`
`address3.setAddress(emailAddress3);`
`address3.setAddressType(BUSINESS_1);`
`user.setPrimaryAddress(address3);`

`RoleDefinition participantRoleDef = new RoleDefinition(community, dt);`
`participantRoleDef.setName("Participant");`
`participantRoleDef.addPrivilege(BeehivePrivilegeEnum.WORKSPACE_MGR);`
`participantRoleDef.addPrivilege(BeehivePrivilegeEnum.CONTENT_MGR);`
`participantRoleDef.addPrivilege(BeehivePrivilegeEnum.USER_MGR);`
`participantRoleDef.setOwner(owner);`

`RoleDefinition viewerRoleDef = new RoleDefinition(community, dt);`
`viewerRoleDef.setName("Viewer");`
`viewerRoleDef.addPrivilege(BeehivePrivilegeEnum.CONTENT_USER);`
`viewerRoleDef.addPrivilege(BeehivePrivilegeEnum.FORUM_WRITER);`
`viewerRoleDef.setOwner(owner);`

`try {`
      `ctx.getUserTransaction().commit();`
`} catch (Exception ex) {`
      `…`
`}`
```

The following code snippet describes how to create a space with participant and viewer members. It looks up the role definitions in the parent community. When the transaction is committed, the JPA framework creates the objects in the collaboration services through the data access connector.
    
```java

SessionContext ctx;
Community community;
User user;
User[] subscribers;
…
RoleDefinition participantRoleDef = null;
RoleDefinition viewerRoleDef = null;

Set<RoleDefinition> roleDefinitions = community.getRoleDefinitions();
for (RoleDefinition def : roleDefinitions) {
    if (def.getName().equals("Participant")) {
        participantRoleDef = def;
    } else if (def.getName().equals("Viewer")) {
        viewerRoleDef = def;
    }
}

Date dt = new Date();

Space icomJPAProjectSpace = new Space(community, dt);
icomJPAProjectSpace.setName("ICOM JPA Project Space");
icomJPAProjectSpace.setOwner(user);

Group participants = new Group(icomJPAProjectSpace, dt);
participants.setName("Participants");
participants.setDescription("Participants of community");
participants.addMemberActor(user);
participants.setOwner(user);

Role projectParticipant = new Role(icomJPAProjectSpace, participantRoleDef, dt);
projectParticipant.setName("ICOM JPA Project Participant");
projectParticipant.addMemberAccessor(participants);
projectParticipant.setAssignedScope(icomJPAProjectSpace);
projectParticipant.setOwner(user);

Group viewers = new Group(icomJPAProjectSpace, dt);
viewers.setName("Viewers");
viewers.setDescription("Viewers of project");
viewers.setOwner(user);
for (User aUser : subscribers) {
    viewers.addMemberActor(aUser);
}

EntityAddress address = new EntityAddress();
URI emailAddress = new URI("mailto:" + "icomJpaDev" + "@" + "java.net");
address.setAddress(emailAddress);
address.setAddressType("BUSINESS_1");
viewers.setPrimaryAddress(address);

Role projectSubscriber = new Role(icomJPAProjectSpace, viewerRoleDef, dt);
projectSubscriber.setName("ICOM JPA Subscribers");
projectSubscriber.addMemberAccessor(viewers);
projectSubscriber.setAssignedScope(icomJPAProjectSpace);
projectSubscriber.setOwner(user);

try {
    ctx.getUserTransaction().commit();
} catch (Exception ex) {
    …
}
```





