These requirements are gathered from requirement elicitation interview and refined through a design process:

## Functional Requirements
FR- Users will authenticate with their username and passwords which they set during registration

FR- Account username will not visible within communities (unless explicitly set) to preserve anonymity. Each user will be given a random user id (specific to that community) when joining to any community. The generated ID will be a non-changing signature for that particular  joining to that particular community. A user account will get the same user ID when joining to a specific community even if user leaves and rejoins the community. The user also has the option to use the accounts own username. 2 options for choosing a nickname (ID) inside a community when joining a community: 

1. Use your accounts username (non-anonymous)
2. Use a signature ID/ username generated for your account and that particular community

FR- There are 4 types of users -looking from a community perspective-:

1. non-members/ wanderers: these type of users will not have access to private communities
2. members: will have access to community -if private-, can create posts, can comment on posts
3. Community moderators/ moderator: Builders of community, community creators and other moderators can add a user as a moderator. Can create new post-templates, ban users
4. Creator/ owner: The account who creates the community has the ownership. The ownership can be transferred. Owner is also a moderator. There can be multiple owners of a community

FR- There should be a basic search and an advanced search where users can filter: communities, post types (post template types), post creator, and filter for specific data fields belonging to a post type
FR- The main page of the application will display the following:
1. For non users: Popular posts (recent, upward trending posts) in an order
2. For registered users: Popular posts from subscribed communities, non-member communities with similar interest (similarity can be inferred by analyzing other users subscribed communities)

FR- Each post will be created by using a post template created by the moderators. A post template dictates the format of the post. It consists of any number of information fields set by the moderator (template creator). An information field consists of three elements:
1. Field name
2. Field data type
3. Requirement of the field (is the field required or not)

FR- All [XSD data types](https://www.ibm.com/docs/en/jfsm/1.1.2.1?topic=queries-xsd-data-types) should be supported by the post templates

FR- Moderators can kick people if they have to.

FR- Moderators cannot kick other moderators, the owner(s) can.

FR- The data cannot be deleted unless it is found to be harmful. Such content requires can be deleted by a moderator.

FR- Communities, data inside communities cannot be deleted but archived.

FR- private communities will require an invitation process to get in.

FR- An owner cannot leave a community without transferring the ownership.

FR- Any type of user can put a profile picture/ avatar 

?FR- Users can pick whatever username they wish.

FR- Users can edit or delete content but, it should be made clear to other users.

FR- There will be an upvote down-vote mechanism to promote dynamic participation

FR- There will be a reporting system for the usage statistics, trending communities etc.

FR- There will not be a direct messaging option for the system

FR- Users should be able to follow other users and see their activities

## Additional notes:

- Feature suggestion: The requirement to be a member of a particular community in order to be able to post can be optional for each community