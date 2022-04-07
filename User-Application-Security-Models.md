Qlik Sense Management Console (QMC) provides control over what each user is able to see in the Qlik Sense Hub. Security models allow the administrator to set up access with different levels of granularity, depending on the deployment situation. The following two models are ones that I have personally set up for clients in the past. These models will work in single-environment deployments, but would be even easier to implement in multi-environment (DEV, UAT, PROD) setups.

_Note_: Always remember that QMC Security Rules are *additive*, meaning that rules cannot take away access. If rules overlap, any rule that grants access will do so, even if another rule for the same resources does not.

As a baseline, it is important to first understand that the "default" security rules. They allow users to view the "Everyone" stream and all applications inside it. Users with the "Professional" license type will be able to also see their personal "Work" area, create new apps, and publish to any streams they have access to. By default, users can only see streams they own. Streams are created by users with administrator privileges through the QMC. Streams are originally "owned" by their creator, but ownership can be transferred by an admin.


These methods require user attributes, and as a result, a User Directory Connector is the first requirement:
### 1. Create a User Directory Connector (UDC)
UDC are used to bring *user attributes* into the Qlik Sense DB. These attributes can then be used in conjunction with security rules to create relationships and control the level of access for each user.  
  
In short, the UDC consists of two sets of data:
- A list of users (userid, name)  
- A list of user attributes in a key-value pair format (userid, type, value)  
This information can be brought in from multiple types of sources (Active Directory, SQL DB, Excel File, etc...)  
More information regarding the setup of UDC is available in the [Qlik manual](https://help.qlik.com/en-US/sense-admin/November2019/Subsystems/DeployAdministerQSE/Content/Sense_DeployAdminister/QSEoW/Administer_QSEoW/Managing_QSEoW/user-directory-connectors-overview.htm)

The result of correctly setting up a UDC is that users will be imported with attributes based on key-value pairs.
For the models below, I have set up the following example


## **Stream Security**
In this simple model, anyone who can access a stream is able to see all applications inside it. This model does not require disabling any of the default Qlik Sense rules. The only requirement is to maintain a list of streams that can be accessed by each user.

Typically, we use a "Production" stream for end users, which only contain the final user applications. We also set up one or more "Development" streams used for the published QVD generators and any other _back-end_ type application not meant for user consumption.

#### 1. Create UDC  
(see *Create a User Directory Connector* above) to bring in a "stream" attribute that connects each user to each stream they should have access to
For this model description, I will be using the following attribute table as an example

_Note_: the "value" must match exactly the name of the stream (case sensitive)  


| userid | type     | value     |
|---|---|---|
| user1  | stream   | stream1   |
| user1  | stream   | stream2   |
| user2  | stream   | stream1   |
  
#### 2. Create a new security rule (stream access)  
**Name:** UDR_Stream  
**Description:** Grants access to applications inside streams whose name matches the user.stream attribute  
**Resource Filter:** Stream_*  
**Actions:** Read  
**Conditions:** (user.stream=resource.name)  
**Context:** Only in Hub  
<img src="https://github.com/eraliod/Qlik-Resources/blob/master/Article%20Images/UDR_Stream.png" width="50%">

_Result:_
- user1 will be able to see stream1 and stream2 and all applications inside of those streams
- user2 will be able to see stream1 and all applications inside of that stream
- neither user will be able to see stream3 or any applications published to that stream

## **App Security**  
In this complex model, each user is only able to see applications which they have been assigned. This model requires modifying default Qlik Sense Security Rules. It is best practice NOT to alter the default rules, but instead to disable them and re-write under a new name.  

The primary benefit of this model is that related applications can be placed inside a single stream, but each user may only see those applications that they have been assigned.  

Typically, we use a "Production" stream for finished applications. We place the user applications as well as QVD generators in their final stage here. In my experience, it is also wise to create one or more "Development" streams for _back-end_ work. This allows a place to test applications with the scheduler, or make recent changes not ready for deployment available for review.  

#### 1. Create UDC  
(see *Create a User Directory Connector* above) to bring in an "app" attribute that connects each user to each application they should have access to  

For this model description, I will be using the following attribute table as an example:
| userid | type     | value     |
|---|---|---|
| user1  | stream   | stream1   |
| user2  | stream   | stream1   |
| user1  | app      | app1      |
| user1  | app      | app2      |
| user2  | app      | app1      |

_Note_: in this example there is a single stream with two apps
  
#### 2. Create a new security rule (stream access)    
Since the default security does not give access to any streams that are not owned by the user, we must still create a security rule that allows users to see streams. There are a few ways I have done this in the past. One way, is to use the method above, where each individual is tied to a stream via user attributes. I find that this works well for production streams, where user access should be tightly controlled.  

#### 3. Disable the default Streams rule  
Rules can be disabled via checkbox in their _Edit_ screen. **Never erase default rules** (best practice)

#### 4. Create new rules (app access)  
This first rule replaces the "Stream" rule you disabled in the prior step. There is only a small addition, highlighted in bold in the "Conditions" section below. It is important to understand that the rule that was disabled allowed users to see all applications inside a stream once they are allowed to see the stream. This replacement rule narrows that further, only allowing access to _specified apps_ by name.  
    
**Name:** UDR_App  
**Description:** Replaces the default "Stream" rule. Users should be able to see individual applications they have access to  
**Resource Filter:** App*  
**Actions:** Read  
**Conditions:** (resource.resourcetype = "App" and resource.stream.HasPrivilege("read") **and user.app = resource.name**) or ((resource.resourcetype = "App.Object" and resource.published ="true" and resource.objectType != "app_appscript" and resource.objectType != "loadmodel") and resource.app.stream.HasPrivilege("read"))  
**Context:** Both in hub and QMC  
<img src="https://github.com/eraliod/Qlik-Resources/blob/master/Article%20Images/UDR_App.png" width="50%">
  
Since we are now required to specify the name of each application for each user, I find it beneficial to create a simple rule that grants access to the contents of common streams such as "Everyone" and (for admins only) "Monitoring Apps" without the need to maintain a name-user list.  
  
**Name:** UDR_CommonApps  
**Description:** Users should be able to read apps in the "Everyone" stream. Admins should be able to see apps in the "Monitoring Apps" stream.steream. All admins are able to see the contents of "Monitoring Apps"  
**Resource Filter:** App_*  
**Actions:** Read  
**Conditions:** (resource.stream.name="Everyone" or (resource.stream.name="Monitoring apps" and (user.roles="RootAdmin" or user.roles="ContentAdmin" or user.roles="SecurityAdmin" or user.roles="DeploymentAdmin" or user.roles="AuditAdmin")))  
**Context:** Only in Hub  
<img src="https://github.com/eraliod/Qlik-Resources/blob/master/Article%20Images/UDR_CommonApps.png" width="45%">
  
_Result:_
- user1 will be able to see app1 and app2 within stream1
- user2 will be able to see app1 within stream1
- both users will be able to see the "Everyone" stream, per the UDR_CommonApps rule

#### 5. Developer Access  
_(optional, but almost necessary for your developers' quality of life) _ 

Developers need security permissions for more than just applications and streams. Data Connections and Reload Tasks are among the most needed resources. In addition, it may be beneficial to allow developers to publish their applications, sheets, and bookmarks to development streams without the need for an admin. There are many of way to implement this, one example below has worked for me in the past.  

This method relies on the practice of maintaining one "Production" stream, and one or more "Development" streams. The production app access is handled by the access rules already outlined in this article. The development streams, however, will use custom properties _(not to be confused with user attributes)_ to tie all the necessary pieces for a good development flow.  

1. Create a Custom Property  
  
**name:** Project  
**Description:** Property designated to all resources associated with a project  
**Resource Types:** Data connections, Reload tasks, Streams, Users  
**Values:** [one entry per project]  

2. Create a new security rule  
  
**Name:** UDR_Project  
**Description:** Gives developers access to the resources related to a project (connections, streams, ...)  
**Resource Filter:** DataConnection_*,ReloadTask_*,Stream_*,User_*,App_*  
**Actions:** Read, Publish, Duplicate  
**Conditions:** resource.@Project=user.@Project or (resource.resourceType="App" and resource.stream.@Project = user.@Project)  
<img src="https://github.com/eraliod/Qlik-Resources/blob/master/Article%20Images/UDR_Project.png" width="45%">
  
3. Remember to tie in all of these elements by adding this custom property to each resource.  
  
* Go to Users, find the developer involved in the project, edit > add custom property  
* Go to Streams, find the development stream related to the project, edit > add custom property  
* Go to Data Connections... same as above  

Another benefit of handling developer access this way is that it circumvents the requirement to tie each user to each published app by name. Given the nature of development, and the propensity for app names to change during that process, I find this separation is necessary to avoid overhead on the admin