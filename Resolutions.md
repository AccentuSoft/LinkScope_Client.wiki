``Resolutions`` are called as such because they take one piece of information, and they "resolve" it to one or more other pieces of information.

Resolutions vary in complexity, from crawling across the web to counting words from a given input. 
Resolutions create entities that eventually can link back into themselves, creating a network of knowledge and connecting new intelligence with old information to clarify relationships between seemingly discrete entities for investigators.
# The Resolutions Pane
The resolutions pane is located on the lower part of the left DockBar:

[[https://github.com/AccentuSoft/LinkScope_Client/blob/main/Repository_Images/5de3194b6929419995c119296df51f28.png]]

Each item in the list is the name of a module that has resolutions loaded into the software. Clicking the arrows next to the module names shows the resolutions made available by the module:

[[https://github.com/AccentuSoft/LinkScope_Client/blob/main/Repository_Images/4c8ad7709af944f390d962e1bc0fc3d7.png]]

Every one of those resolutions listed can be executed on one or more entity types to help with your investigation.

# Resolution Window
In order to execute a resolution double-click on the resolution you would like to execute, and then the resolution window will popup:

[[https://github.com/AccentuSoft/LinkScope_Client/blob/main/Repository_Images/734206fc76f64df29cc1062e8424ef39.png]]

Every resolution can have one or more parameters. The parameter ``Entities`` is where you have to select which entity or entities the resolution will be executed with.

#### Resolutions under the ``Core`` category are what the software comes with. Anything not in the ``Core`` category is a resolution made available by the installed modules.

When selecting an entity only the resolutions that can be executed on it will be displayed under the resolutions pane:

[[https://github.com/AccentuSoft/LinkScope_Client/blob/main/Repository_Images/cd8c7a40d0094fcfa179811d51c7d746.png]]

Some resolutions will require an ``api key`` due to using third party services that aren't associated with AccentuSoft. 

When you have selected the entities you want the resolution to run on, click on ``Next``.

After filling in any required parameters, click ``Accept`` to run the resolution. 
Give the resolution the some time to run (it varies from resolution to resolution, depending on the amount of nodes passed to it and data to be processed).

Note that you can select entities on the canvas to see which resolutions can run on them. If you have nodes selected, double-clicking a resolution will automatically configure the entities to run on to be the entities represented by the selected nodes. If no other parameters are required by the resolution, then the resolution will run immediately.

# Resolution Results

[[https://github.com/AccentuSoft/LinkScope_Client/blob/main/Repository_Images/3e2c7bb4fd16465e9e87602155380c7b.png]]

Resolutions can create zero or more nodes after concluding their operation. If 15 or more nodes would be generated, the resulting nodes are put into a Group node. This limit can be changed in ``File`` -> ``Settings`` -> ``Project Settings`` and increasing or decreasing the value in ``Resolution Result Grouping Threshold``.

Right-click the Group node to ungroup the nodes within, or drag out nodes from the entity list presented when selecting the Group node.

Sometimes, resolutions run into errors. In that case, pop ups may be presented by the resolution to inform the user that something has gone wrong. In most cases, this could be a temporary interruption in the network connection. Re-running the resolution after some time should circumvent small issues.