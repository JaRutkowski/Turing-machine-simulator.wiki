Guid the requirements, specification, design, development, testing, maintenance and improvement of systems. Dedicate for managers, engineers, testers and people with domain knowledge.

# User Requirements
Despite the project simplicity and its characteristics in the first phase - 'The idea' including initialization and analysis and planning - the user requirements was extracted using simplified Goal-Driven Design (GDD). This methodology is used to supports the realization products, websites, web applications. The most important element of product design was user requirements. There are no stakeholders and needs of business realationships, channels, brand interactions analisys that makes GDD simply. The idea of GDD can be presented by following picture:

<div align="center"><a href="url"><img src="https://cdn-images-1.medium.com/max/1600/0*JaJhFxQ3oIEotnrA.png" height="400"></div><div align="center"><b>'Goal-Driven Design' in 3 Steps [medium.com]</b></div>

Sepcified user requirements:
1. Goals
* (a) Turing machine configuration
* (b) Turing machine graphic interpretation
* (c) Instantaneous state description
* (d) Input type validation
2. Functions
* (AD.a) Creating turing machine graph representation using file
* (AD.a) Loading turing machine graph representation from file
* (AD.a) Editing turing machine graph representation using file
* (AD.b) Drawing graph and turing machine parameters definition
* (AD.b) Drawing animation for turing machine process representation
* (AD.c) Using memory for accessing instantaneous state description in graphic representation
* (AD.d) Validating input type after loading or editing turing machine configuration
3. Structures
* (AD.a) File
* (AD.a) Graph
* (AD.a) File-Graph mapper
* (AD.c, AD.d) Turing machine

# Functional Specification
A collection of system features desired for application saying how the system should implement the requirements delivered by a imperative statements (subject, aux. verb, main verb, object).

1.1 Subject - User, object - Graph
* The _user_ will _create_ the _Graph_ using file editor.
* The _user_ will _load_ the _Graph from file_.
* The _user_ will _edit_ the _Graph from file_.

1.2 Subject - User, object - Turing machine
* The _user_ will _start_ the _Turing machine_.
* The _user_ will _navigate_  between the states of the _Turing machine_.
* The _user_ will _reset_  between the _Turing machine_.

2.1 Subject - System
* The _system_ will _validate_ the created _graph_.
* The _system_ will _save_ the created _graph_.
* The _system_ will _save_ the edited _graph_.

2.2 Subject - System, object - Turing machine
* The _system_ will _start_ the animation of _Turing machine_ process.
* The _system_ will _reset_ the memory of _Turing machine_ instantaneous states and GUI Turing machine representation.

# Design Documents
Described in previous chapters user requirements - goals, functions and strutures are realisated be the graphic user interface. It is defined in the application mockup created by [Lumzy.com](http://lumzy.com/) based on that appropriate GUI is created in the application. The GUI project consist of:

1. windows - the main container which contains panels, controls like buttons, tex fields.
2. panels - container which is used for grouping elements conected with the same business logic
3. controls - graphic user interface elements used for interaction with user, can trigger action or store informations.

Application consist of three windows and dialogs using for informing user about problems, warnings, giving tips. Below is the list of application windows:

| Window name   | Window main roles | Window elements |
| ------------- |:--------------------------------------:| :----------------------|
| Main window   | Representation of process animation        | Menu bar, Graph panel, Turing machine configuration panel, Navigation panel |
| File window   | Browsing, creating, editing graphs files   | Directory field, directory panel, 'save' button, 'save as...' button, 'cancel' button |
| Editor window | Browsing, creating, deleting graphs files  | File name label, graph editor panel, 'save' button, 'save as...' button, 'cancel' button   |

### Main window
Main window has number (MW001) and inludes menu bar that is using for navigation between core functionalities of the application. It consist of following elements:
* Button 'Create' - its actions opens window "Editor window (EW001)" in CREATE context that cause visibility of 'Save as..' and 'Close' buttons on the derivatives window.
* Button 'Load' - its actions opens window "File window (FW001)" in LOAD context that cause visibility of 'Open' and 'Close' buttons on the derivatives window.
* Button 'Edit' - its actions opens window "Editor window (EW001)" in MODIFY context that cause visibility of 'Save' and 'Close' buttons on the derivatives window.
* Button 'Save'
* Button 'Save as..'
* Button 'Exit' - its actions cause closing application.

# Project Plan

# Design Documents

# Configuration Management

# Test Plan

# User Training Plan

# Acceptance Tests