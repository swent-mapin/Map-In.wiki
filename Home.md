## Architecture Diagram

Below is a view of a Github-Integrated (using mermaid) Architecture Diagram.

``` mermaid 

graph TD
    %% PALETTE: Red-Blue-Yellow
    classDef ui fill:#bbdefb,stroke:#0d47a1,stroke-width:2px,color:#000000;
    classDef repo fill:#fff9c4,stroke:#fbc02d,stroke-width:2px,color:#000000;
    classDef source fill:#ffcdd2,stroke:#c62828,stroke-width:2px,color:#000000;
    classDef feature fill:none,stroke:#90a4ae,stroke-width:2px,stroke-dasharray: 5 5;

    %% VISUAL TWEAK: Make lines smooth curves to reduce visual "knots"
    linkStyle default interpolate basis

    subgraph "UI Layer (Presentation)"
        %% CHANGE: Spread features horizontally to reduce overlapping arrows
        direction LR

        subgraph AuthFeat ["Auth Feature"]
            direction TB
            AuthVM([Auth ViewModel])
            SignIn[SignIn Screen]
            BioLock[Biometric Lock]
            AuthVM <--> SignIn
            AuthVM <--> BioLock
        end

        subgraph MapFeat ["Map Feature (Core)"]
            direction TB
            MapVM([Map ViewModel])
            MapScreen[Map Screen]
            MapSheet[Bottom Sheet]
            MapVM <--> MapScreen
            MapVM <--> MapSheet
        end

        subgraph EventFeat ["Event Feature"]
            direction TB
            EventVM([Event ViewModel])
            AddEvent[Add/Edit Event Screens]
            EventList[Event List/Details]
            EventVM <--> AddEvent
            EventVM <--> EventList
        end

        subgraph SocialFeat ["Social Feature"]
            direction TB
            ChatVM([Chat/Friends ViewModel])
            ChatScreens[Chat & Friend Screens]
            ChatVM <--> ChatScreens
        end
        
        subgraph ProfileFeat ["Profile Feature"]
            direction TB
            ProfileVM([Profile ViewModel])
            ProfileScreen[Profile Screen]
            ProfileVM <--> ProfileScreen
        end
    end

    subgraph DataLayer ["Data Layer (Business Logic)"]
        %% CHANGE: Spread Repos horizontally to match the UI layer above
        direction LR
        UserRepo[User Profile Repository]
        EventRepo[Event Repository]
        LocRepo[Location Repository]
        ChatRepo[Conversation/Chat Repository]
        AIRepo[AI Assistant Repository]
    end

    subgraph ExternalData ["External and Local Data"]
        direction LR
        Firestore[(Cloud Firestore)]
        Room[(Local Room DB)]
        Mapbox{{Mapbox API}}
        AIService{{"AI Service (Local/Stub)"}}
    end

    AuthVM --> UserRepo
    ProfileVM --> UserRepo
    
    MapVM --> LocRepo
    MapVM --> EventRepo
    MapVM --> UserRepo
    
    EventVM --> EventRepo
    EventVM --> LocRepo
    EventVM --> AIRepo
    
    ChatVM --> ChatRepo
    ChatVM --> UserRepo

    UserRepo --> Firestore
    EventRepo --> Firestore
    EventRepo --> Room
    ChatRepo --> Firestore
    AIRepo --> AIService
    
    LocRepo --> Mapbox
    
    class AuthVM,SignIn,BioLock,MapVM,MapScreen,MapSheet,EventVM,AddEvent,EventList,ChatVM,ChatScreens,ProfileVM,ProfileScreen ui;
    class UserRepo,EventRepo,LocRepo,ChatRepo,AIRepo repo;
    class Firestore,Room,Mapbox,AIService source;
    class AuthFeat,MapFeat,EventFeat,SocialFeat,ProfileFeat feature;


```

As arrows are crowded in the repo part, for better visibility, [click here to access an Excalidraw diagram](https://excalidraw.com/#json=frcAnuGsxNtZ8QnhpQ_nH,xLeBgQut5ba3iwm0UIbUhA). We also also give a PNG below.

<img width="4955" height="2133" alt="euh" src="https://github.com/user-attachments/assets/be76fa1a-169a-418e-b11d-e98626cdfab1" />



## APK 

### M1
In Artifacts of this run: https://github.com/swent-mapin/Map-In/actions/runs/18577552647 

### M2
[Download Link](https://github.com/swent-mapin/Map-In/actions/runs/19355740323/artifacts/4565069259)

## Figma
Here's the link of our Figma :
[Link](https://www.figma.com/design/1O4tdBFh8A6mPBKelmKLjo/Map-In?node-id=30-2&p=f&t=Mpc9dj28ttfj9CKq-0)

Figma version for the M1: [Link](https://www.figma.com/design/1O4tdBFh8A6mPBKelmKLjo/Map-In?version-id=2275690016325390039&node-id=238-48&p=f&t=2B8ru3yUVYpRWBZv-0)

Figma version for the M2: [Link](https://www.figma.com/design/1O4tdBFh8A6mPBKelmKLjo/Map-In?version-id=2286119313603404207&node-id=415-64&p=f&t=TAdktZvEnuV0JmuZ-0)

## Architecture Diagram

Here's the Architecture Diagram:

The following image doesn't show properly because it's very wide. We suggest downloading it or opening it in a new tab. We Are sorry for the inconvenience. 

<img width="6708" height="1412" alt="test" src="https://github.com/user-attachments/assets/dbc23861-66e2-48d8-af65-4434c6fe93d5" />


## Decisions
We held our first team meeting and aligned on the initial setup, communication tools, and project organization.  
Further decisions will be documented here as the project progresses.

## Stand-Up meetings
The stand-up meetings are on Monday at 7pm and on Thursday on 3pm.

## Naming Conventions

### Branch Naming Conventions
- `feat/feature-name`        New features
- `fix/issue-number`        Bug fixes  
- `refactor/component-name`    Code improvements
- `docs/section-name`          Documentation updates
- `test/package-name`          Test additions

### Commits Naming Conventions

#### Format
`<type>[optional scope]: <short description>`

#### Allowed types
- **feat** → add a new feature  
  _Ex: `feat(api): add event clustering`_
- **fix** → fix a bug  
  _Ex: `fix(auth): resolve token expiration issue`_
- **docs** → documentation only (no code changes)  
  _Ex: `docs(readme): add setup instructions`_
- **style** → code style/formatting only (no logic changes)  
  _Ex: `style: reformat code with Prettier`_
- **refactor** → code changes that neither fix a bug nor add a feature  
  _Ex: `refactor(db): extract query builder logic`_
- **perf** → performance improvements  
  _Ex: `perf(cache): reduce response latency by 20%`_
- **test** → add or update tests  
  _Ex: `test(user): add integration tests for profile update`_
- **chore** → maintenance tasks (dependencies, configs, scripts)  
  _Ex: `chore(deps): bump Firebase SDK to v11.3.0`_
- **build** → changes to the build system or external dependencies  
  _Ex: `build(gradle): add release signing config`_
- **ci** → changes to CI/CD configuration or scripts  
  _Ex: `ci(github-actions): add lint workflow`_
- **revert** → revert a previous commit  
  _Ex: `revert: feat(auth): add social login`_

## Code review processes
- Each PR must be reviewed by at least one teammate, thoroughly and in time, to avoid blocking others.  
- Reviews should check both **design** (patterns, integration risks) and **implementation** (bugs, clarity).  
- Read the full code: comment on mistakes, improvements, or unclear parts; ask questions if needed.  
- Make clear comments theme (e.g., **Important**, **Question**, **Nitpick**, ...) and focus on the **code, not the author**.  
- Positive feedback is encouraged; acknowledge good solutions.

## Communication protocols
- Use `Handle-merges-and-conflicts` channel in Discord.  