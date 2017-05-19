Most of the ICOM classes are derived from the Entity class. This class provides for a persistent identifier and access control. Objects that will be stored in a database should be Entity objects. This is consistent with entity-relationship modeling and with object-relational mapping frameworks such as JPA.

The ICOM core model is divided into three main branches: Subject, Artifact and Scope. The Subject branch defines Role, Group, and Actor classes, to represent entities that have rights to perform actions on other entities. The Artifact branch includes generic components like Folder, Document, and Message, and more specialized ones like HeterogeneousFolder which is a common type of Folder, and UnifiedMessage which is a common type of Message. An artifact is a result of a communication, cooperation, content creation, or in general a collaboration activity. The Scope branch brings together the concepts from Subject and Artifact. It defines Community and Space, where Communities aggregate Actors and Spaces aggregate Artifacts.

# ICOM Extensions

The extension modules provided by ICOM cover the most common areas of collaboration applications:

* Contact management for information about people and organizations.
* * AddressBook extension module
* * Presence extension module
* Time and schedule management
* * FreeBusy extension module
* * Calendar extension module
* Task management
* * TaskList extension module
* Communication and meeting management
* * Conference extension module
* * Forum extension module

Extensions to ICOM are encouraged, but to ensure interoperability with other ICOM-compliant systems, such extensions must be submitted to the ICOM TC for discussion and standardization in later versions.

Most of the extension modules described below define concrete subclasses of the class Folder, and the Artifacts that they contain. However, this is not always true. For example, Presence and FreeBusy extension modules do not include any subclasses of either Folder or Artifact.

In the rest of this article, we describe each of the extension modules in detail, including both the classes and the relationships between them. To illustrate the design of the extension modules, we will use the following simple running example:

Jamie is working for a large company, where he is responsible for managing a small team of people working on multiple customer projects in parallel. He receives large quantities of emails on a wide array of topics, from team members, colleagues from other parts of the company, project partners, suppliers, customers, and auto-generated emails from the various company productivity systems, like the internal task tracker and discussion forums, the external bug tracking system, and more.

Jamie is a very organized person who likes to designate separate project spaces to track the project activities. His own personal workspace is very organized and project spaces are kept apart. Each customer project is designated a project space to administer the participants, roles, access rights, and maintain provenance for decisions and sources of information. The customers are also included as participants in their respective project spaces. To efficiently coordinate projects, he has a semi-automatic email parsing system to identify customer requests received via email. He implemented an automated project organizer that coordinates activities in a project space for each customer request received via email. The following code snippet in Jamie's automated project organizer sets up a project space and project group members from the email participants list in a customer email.

```java

public class ProjectOrganizer {
    
    Session session;
    Space projectSpace;

    public Space getProjectSpace(String projectName) {
        Space projectSpace = findSpaceByName(projectName);
        if (projectSpace == null) {
            Community community = findCommunityByName("Project Management Community");
            Owner owner = session.getActor();
            Date dt = new Date();
            projectSpace = new Space(community, dt);
            projectSpace.setName(projectName);
            projectSpace.setDescription("A space to coordinate a project");
            projectSpace.setOwner(owner);
        }
        return projectSpace;
    }
                
    public Community findCommunityByName(String name) {
        String queryText = "select c from Community c where c.name = :name";
        EntityManager manager = session.getManager();
        Query query = manager.createQuery(queryText);
        query.setParameter("name", name);
        Community community = (Community)query.getSingleResult();
        return community;
    }
    
    public Space findSpaceByName(String name) {
        String queryText = "select s from Space s where s.name = :name";
        EntityManager manager = session.getManager();
        Query query = manager.createQuery(queryText);
        query.setParameter("name", name);
        Space space = (Space)query.getSingleResult();
        return space;
    }
    
    public Group getProjectGroup(String projectName) {
        String groupName = projectName + "Participants";
        Group group = findGroupByName(projectSpace, groupName);
        if (group == null) {
            Community community = projectSpace.getParent();
            group = findGroupByName(community, groupName);
        }
        if (group == null) {
            Date dt = new Date();
            Owner owner = session.getActor();
            Group participants = new Group(projectSpace, dt);
            participants.setName(groupName);
            participants.setDescription("A group of project participants");
            owner.addAssignedGroup(participants);
        }
        return group;
    }
    
    public Group findGroupByName(Extent extent, String name) {
        String queryText = "select g from Group g where g.parent = :extent and g.name = :name";
        EntityManager manager = session.getManager();
        Query query = manager.createQuery(queryText);
        query.setParameter("extent", extent);
        query.setParameter("name", name);
        Group group = (Group)query.getSingleResult();
        return group;
    }
    
    public void addProjectMembers(Group group, UnifiedMessage email) {
        Person self = session.getPerson();
        self.addAssignedGroup(group);
        Participant sender = email.getSender();
        Person client = (Person)sender.getParticipant();
        client.addAssignedGroup(group);
        for (UnifiedMessageParticipant participant : email.getToReceivers()) {
            Addressable addressee = participant.getParticipant();
            if (addressee instanceof Actor) {
                ((Actor)addressee).addAssignedGroup(group);
            }
        }
        for (UnifiedMessageParticipant participant : email.getCcReceivers()) {
            Addressable addressee = participant.getParticipant();
            if (addressee instanceof Actor) {
                ((Actor)addressee).addAssignedGroup(group);
            }
        }
    }

    public void coordinateProject(UnifiedMessage email) {
        instantMessageNotify(email);
        String projectName = "";
        Participant sender = email.getSender();
        Person customer = (Person)sender.getParticipant();
        if (customer != null) {
            projectName += customer.getCompany() + " c/o ";
        }
        projectName += sender.getParticipantName() + " Project";
        projectSpace = getProjectSpace(projectName);
        Group group = getProjectGroup(projectName);
        addProjectMembers(group, email);
        AddressBook addressBook = createProjectContacts(email);
        FreeBusyInterval interval = findFreeInterval(group);
        Calendar calendar = getProjectCalendar(projectName);
        Occurrence meeting = createProjectMeeting(calendar, group, interval, email);
        TaskList taskList = getProjectTaskList(projectName);
        Task task = createProjectTask(taskList, group, interval.getStartDate(), email);
        Conference conference = getProjectConference(projectName);
        setupConference(conference, group, meeting);
        Forum forum = getForum(projectName);
        Discussion discussion = startDiscussionThread(forum, email);
        session.getManager().getTransaction().commit();;
    }

```
In the following sections, we describe how each ICOM extension module is relevant to this project organizer scenario.

## AddressBook Extension Module

The AddressBook extension module defines the entities necessary for the management of contact information about people. The module is very simple from the point of view of number of classes, there are only two, as shown in Figure 1:

![](https://github.com/ericschan/open-icom/blob/master/figures/AddressBook.jpg)

Figure 1. The elements of the AddressBook extension module - managing contact information.

* PersonContact - represents contact information about a person. The fields of this class follow the standard VCard format, but not exclusively. The class diagram is shown in Figure 2. A PersonContact can have instances of Person attached to it.
* AddressBook - is a specialized Folder type which can only contain PersonContact or other AddressBook objects.

![](https://github.com/ericschan/open-icom/blob/master/figures/Contact.jpg)

Figure 2. Class diagram of PersonContact.

Note: A PersonContact does not represent a person, but rather contact information about a person. Although both are Addressables, PersonContact is a subclass of Artifact, while Person is a subclass of Actor, and belongs in the core model. The two are connected by the bookmark property from PersonContact. This property can take as value an instance of Person.

## Usage example

Jamie sets up a project organizer software agent that performs simple actions in response to particular messages in his Inbox, actions that update a project AddressBook based on the senders and recipients in the messages. If a sender or any one of the recipients of the emails are not already in the project address book, they are automatically added. The following code snippet in the project organizer creates the address book if necessary, queries the contacts by the email addresses, and adds new contacts to the address book if necessary.

```java

public class ProjectOrganizer {
    
    Session session;
    Space projectSpace;
    ...

    public AddressBook createProjectContacts(UnifiedMessage email) {
        String projectName = projectSpace.getName();
        AddressBook projectAddressBook = getProjectAddressBook(projectName);
        UnifiedMessageParticipant sender = (UnifiedMessageParticipant) email.getSender();
        addContact(projectAddressBook, sender);       
        for (UnifiedMessageParticipant participant : email.getToReceivers()) {
            addContact(projectAddressBook, participant);
        }
        for (UnifiedMessageParticipant participant : email.getCcReceivers()) {
            addContact(projectAddressBook, participant);
        }
        return projectAddressBook;
    }

    public AddressBook getProjectAddressBook(String projectName) {
        String addressBookName = projectName + "Address Book";
        AddressBook projectAddressBook = findAddressBookByName(projectSpace, addressBookName);
        if (projectAddressBook == null) {
            Date dt = new Date();
            projectAddressBook = new AddressBook(projectSpace, dt, dt);
            projectAddressBook.setName(addressBookName);
        }
        return projectAddressBook;
    }

    public AddressBook findAddressBookByName(Extent extent, String name) {
        String queryText = "select a from AddressBook a where a.parent = :extent and a.name = :name";
        EntityManager manager = session.getManager();
        Query query = manager.createQuery(queryText);
        query.setParameter("extent", extent);
        query.setParameter("name", name);
        AddressBook addressBook = (AddressBook)query.getSingleResult();
        return addressBook;
    }

    public PersonContact addContact(AddressBook addressBook,
                                    UnifiedMessageParticipant participant) {
        String name = participant.getDisplayName();
        String emailAddress = participant.getCanonicalAddress();
        EntityAddress address = new EntityAddress();
        try {
            URI uri = new URI(AddressSchemeEnum.MAILTO.name(), emailAddress, (String)null);
            address.setAddress(uri);
        } catch (Exception ex) {
            throw new RuntimeException(ex);
        }
        PersonContact personContact = findContact(addressBook, name, address);
        if (personContact == null) {
            Date dt = new Date();
            personContact = new PersonContact(addressBook, dt, dt);
            personContact.setName(name);
            personContact.setPrimaryAddress(address);
        }
        return personContact;
    }

    public PersonContact findContact(AddressBook addressBook, String name, EntityAddress address) {
        String queryText =
	    "select p from PersonContact p where p.parent = :addressBook and 
                (p.name = :name or p.primaryAddress = :address or :address member of p.addresses)";
        EntityManager manager = session.getManager();
        Query query = manager.createQuery(queryText);
        query.setParameter("addressBook", addressBook);
        query.setParameter("name", name);
        query.setParameter("address", address);
        PersonContact personContact = (PersonContact)query.getSingleResult();
        return personContact;
    }

    public void coordinateProject(UnifiedMessage email) {
	...
        AddressBook addressBook = createProjectContacts(email);
        ...
        session.getManager().getTransaction().commit();;
    }
}
```

## Presence Extension Module

The Presence extension module defines three principal types, and three respective enumeration types, as shown in Figure 3:

![](https://github.com/ericschan/open-icom/blob/master/figures/Presence.jpg)

Figure 3. The elements of the Presence extension module.

* Presence - describes the contact methods and activities of a person. It does not belong to any of the three main branches of the core model and is not a subclass of Entity.
* ContactMethod - describes how a person can be contacted, under given circumstances.
* Activity - describes what a person is doing.

A presence provides location information, a list of contact methods, and a list of activities describing what a person is doing. The presence information allows clients to choose any one of the contact methods based on circumstances. Only the person who owns the presence is allowed to change it, while everyone else may only have read-only access to it. Such mutability model of presence object is controlled by PresenceEditMode enumeration type.

A contact method provides information about the connection type and status, as well as priority. The possible values for the status are given by the ContactReachabilityStatus enumeration type. At a given time, a Presence can have several or none contact methods available.

A presence instance may be associated with activities. Activities have a start and an end time, and are tied to a reference entity, which can be a task, an event, or a conference. The types of activities are listed by the ActivityType enumeration.

Usage example

Occasionally Jamie receives urgent email requests, about which he wants to be notified immediately, depending on his presence status. The code below shows how his email filter checks his presence and notifies him accordingly.

```java
public class ProjectOrganizer {
    
    Session session;
    Space projectSpace;
    ...
    
    public void instantMessageNotify(UnifiedMessage message) {
        Person self = session.getPerson();
        Priority priority = message.getPriority();
        if (priority == PriorityEnum.High) {
            String subject = message.getSubject();
            String sender = message.getSender().getName();

            Presence presence = self.getPresence();
            Collection<Activity> currentActivities = presence.getActivities();
            for (Activity activity : currentActivities) {
                ActivityType activityType = activity.getActivityType();
                if (activityType == ActivityTypeEnum.Meeting) {

                    String imSubject = "High priority message " + subject + " from " + sender;
                    SimpleContent simpleContent = new SimpleContent();
                    OutputStream stream = simpleContent.getOutputStream();
                    try {
                        stream.write(imSubject.getBytes());
                    } catch (Exception ex) {
                        throw new RuntimeException(ex);
                    }
                    simpleContent.setMediaType("text/html");
                    simpleContent.setCharacterEncoding("UTF-8");
                    simpleContent.setContentEncoding("8bit");

                    Participant me = new Participant(self);

                    Date dt = new Date();
                    InstantMessage im = new InstantMessage(null, dt, dt);
                    im.setContent(simpleContent);
                    im.addToReceiver(me);
                    im.setDescription("Urgent email notification");
                    
                    InstantMessageFeed feed = self.getInstantMessageFeed();
                    feed.addOutboundInstantMessages(im);
                }
            }
        }
    }

    public void coordinateProject(UnifiedMessage email) {
        instantMessageNotify(email);
        ...
        session.getManager().getTransaction().commit();;
    }

} 
```

## FreeBusy Extension Module

The FreeBusy extension module provides two types for time management. It complements the Calendar extension module described in the next section.

* FreeBusy - specifies the free and busy intervals of one or more participants. This class contains the list of participants and the list of FreeBusyIntervals.
* FreeBusyInterval - specifies an interval of time, which can be used for scheduling an event, depending on its availability. The availability of an interval is given by its type.

![](https://github.com/ericschan/open-icom/blob/master/figures/FreeBusy.jpg)

Figure 4. The elements of the FreeBusy extension module.

Figure 4 shows the relationship between the types and their properties. The FreeBusyType enumeration defines different possible ways of classifying a time interval. Values are Free, Busy, Tentative, OutsideAvailableHours, OutOfOffice, and OtherFreeBusyType.

## Usage example

Scheduling meetings is a routine task in Jamie’s job. He has several recurring meetings: weekly meetings with his group, bi-weekly meetings with suppliers, and occassional meetings with customers. Most of his meetings are scheduled via email, usually not more than a week in advance.

When a client requests a meeting via email, Jamie schedules the meeting at a time when all colleagues working on the client's project are available. The following code snippet in the project organizer finds a list of possible times for the meeting, by automatically checking the availability of the team members who must attend.

```java

public class ProjectOrganizer {
    
    Session session;
    Space projectSpace;
    ...
   
    public FreeBusyInterval findFreeInterval(Group group) {          
        Date start = new Date();
        GregorianCalendar gregorian = new GregorianCalendar();
        gregorian.setTime(start);
        gregorian.add(java.util.Calendar.DAY_OF_MONTH, 5);
        Date end = gregorian.getTime();            
        FreeBusy freeBusy = session.loadFreeBusyOfActors(group.getMemberActors(), start, end);
        FreeBusyInterval free = selectPreferredFreeInterval(freeBusy.getIntervals());
        return free;
    }
    
    FreeBusyInterval selectPreferredFreeInterval(Collection<FreeBusyInterval> intervals) {
        for (FreeBusyInterval interval : intervals) {
            if (interval.getFreeBusyType() == FreeBusyTypeEnum.Free) {
                if (isPreferred(interval.getStartDate(), interval.getEndDate())) {
                    return interval;
                }
            }
        }
        return null;
    }
    
    private boolean isPreferred(Date start, Date end) {
        boolean preferred;
        // evaluate preferences
        return preferred;
    }

    public void coordinateProject(UnifiedMessage email) {
        ...
        FreeBusyInterval interval = findFreeInterval(group);
        Calendar calendar = getProjectCalendar(projectName);
        Occurrence meeting = createProjectMeeting(calendar, group, interval, email);
        ...
        session.getManager().getTransaction().commit();;
    }

}
```

## Calendar Extension Module

The Calendar extension module defines the objects needed to manage events and series of events. There are three principal types, shown in Figure 5, and five enumeration types. The main types are:

* Calendar - describes a specialized type of folder, which contains time management artifacts, like Occurrences and OccurrenceSeries.
* Occurrence - represents an event artifact, which is stored in a calendar. It can be standalone, or it can belong to an OccurrenceSeries.
* OccurrenceSeries - represents a recurring event series.
* OccurenceParticipant - extends the Participant type defined by the core model, by adding a status property.

