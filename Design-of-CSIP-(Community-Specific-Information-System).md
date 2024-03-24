# Use Case Diagram
The following diagram depicts actions which can be taken by different type of actors.
Note that there is a hierarchy relationship between registered actors: Community Owner -> Community Moderator -> Normal User
Each sub-class inherits parent-class functionality and introduces privileges/ actions, that cannot be performed by the parent class.
Therefore inherited actions from a parent user class are not represented in the diagram unless it has a different meaning due to class differences.
E.g: 
- A normal user can create a post -> A moderator can create a post also, and this functionality is not included in the diagram, it can be inferred.
- All three types of users can perform the action "Leave Community" but it has different meanings corresponding to that specific actor type:
  - When a normal-user leaves a community, they stop following that community, cannot post to or will not get any update notifications from that community
  - When a moderator leaves a community they moderate, they leave it as a user and a moderator, which may result in cancellation of moderator related actions, that are in a processing status.
  - When an owner leaves a community they are owner in (which cannot be allowed if there is no other owner(s) in the community, unless the community is archived), which may result in cancellation of owner related actions, that are in a processing status.

![Use Case Diagram](https://github.com/DorukBu/swe573/assets/54140709/2d9be62f-02b7-4b57-8dcd-8bff1891ae95)

# Class Diagram
The following class diagram provides more insight to the project components approaching the black-box design from another point of view.

![Class Diagram](https://github.com/DorukBu/swe573/assets/54140709/b201b3ce-62d6-47f4-a6ac-8bd9e1be06b2)


