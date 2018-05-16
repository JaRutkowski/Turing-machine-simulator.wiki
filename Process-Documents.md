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

# Graphic user interface project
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

### Main window - MW001
Main window has number (MW001) and includes menu bar that is using for navigation between core functionalities of the application. It consist of following elements:
1. File
* Button 'Create' - its action opens window "Editor window (EW001)" in CREATE context that cause visibility of 'Save as..' and 'Close' buttons on the derivatives window. The hot key that triggers the action is 'Ctrl+N'.
* Button 'Load' - its action opens window "File window (FW001)" in LOAD context that cause visibility of 'Open' and 'Close' buttons on the derivatives window. The hot key that triggers the action is 'Ctrl+L'.
* Button 'Edit' - its action opens window "Editor window (EW001)" in MODIFY context that cause visibility of 'Save' and 'Close' buttons on the derivatives window. The hot key that triggers the action is 'Ctrl+E'.
* Button 'Exit' - its action cause closing application. The hot key that trigger the action is 'Alt+F4'.

2. Control
* Button 'Run/Pause' - its action runs or pause the turing machine animation (presented in MW001). The hot key that triggers the action is 'Ctrl+up'.
* Button 'Step back' - its action shows previous step in that was the turing machine if it is not in the first state - it change the state of the graph panel in MW001. The hot key that triggers the action is 'Ctrl+left'.
* Button 'Step forward' -its action shows next step in that will bethe turing machine if it is not in the terminal state - it changes the state of the graph panel in MW001. The hot key that triggers the action is 'Ctrl+right'.
* Button 'Reset' - its action reset the state of the graph to te initial state that was loaded from file. The hot key that triggers the action is 'Ctrl+down'.
* Button 'Jamp to step...' - its action open the window **_//TODO window Jamp to state..._** and moves to selected state. The hot key that triggers the action is 'Ctrl+J'.

3. About

### File window - FW001
File window has number (FW001) and includes directory field, directory panel, that are using for choosing file directory. It consist of following elements:
* Button 'Open' - its action opens choosen file and returns to MW001.
* Button 'Close' - its action close opened window. The hot key that triggers the action is 'Esc'.

### Editor window - EW001
Editor window has number (EW001) and includes file name label representing name of opened file, graph editor panel used for graph modifications, 'save' button or 'save as...' buttons use for saving changes, graph and 'cancel' button=. It consist of following elements:
* File name label - it represents name of opened file.
* Graph editor panel - its contains choosen file content that is the representation of graph. It can be changed using proper rules. File has specific strucutre that is described in the chapter **_//TODO chapter name_**.
* Button 'Save' - its action saves changes to file without opening FW001. The hot key that triggers the action is 'Ctrl+S'.
* Button 'Save as...' - its action saves new graph to file that is created in the proper directory after opening FW001. The hot key that triggers the action is 'Ctrl+Alt+S'.
* Button 'Close' - its action close opened window. The hot key that triggers the action is 'Esc'.

# Design Documents

# Project Plan

# Configuration Management

# Test Plan

# User Training Plan

# Acceptance Tests