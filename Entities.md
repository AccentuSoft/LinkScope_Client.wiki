## Introduction
Entities (also called 'nodes' or 'items') are discrete pieces of information that have a set of attributes that describe them. Entities can be a person, an organization, a geographic location, or something completely custom, defined by the user.

Entities are displayed as small icons on the canvas panels, sometimes linked together in a parent / child relationship. Such relationships show which pieces of information are derived from others.

# The Entities Pane
The Entities pane is displayed by default on the left side dockbar, and displays a list of entity groups:

[[https://github.com/AccentuSoft/Nexus_Client/blob/main/Repository_Images/00c7df89af924aec9e715fc8b50deb37.png]]

Every one of those groups, once expanded, will show the list of entity types belonging to that group:

[[https://github.com/AccentuSoft/Nexus_Client/blob/main/Repository_Images/650f91220a29451586bc89f715deca73.png]]

These entity icons can then be dragged and dropped from the pane to the canvas, to create a new entity of the specified type.
# Entities

In order to place an entity onto the canvas you have to drag & drop it on your desired location. 
As soon as you release the entity on the canvas, the 'Properties Editor' will pop up:

[[https://github.com/AccentuSoft/Nexus_Client/blob/main/Repository_Images/1f35b7bdb28348dd82f02ea10cf71415.png]]

Fill the info, then click confirm. The Entity then appears on the Canvas.
The Properties Editor can later be accessed by double-clicking on the selected entity. 
This allows the user to update the information manually as the investigation progresses.

[[https://github.com/AccentuSoft/Nexus_Client/blob/main/Repository_Images/8d87c8637a164ed284c8eeafe767490d.png]]

Entity details can easily be referenced by clicking or hovering over them, and the Entity Details will appear on DockBar Two:

[[https://github.com/AccentuSoft/Nexus_Client/blob/main/Repository_Images/1f35b7bdb28348dd82f02ea10cf71415.png]]

#### Note: Any entity with a 'Latitude' and 'Longitude' will be drawn as a marker on the world map, with its primary field acting as the Label:

[[https://github.com/AccentuSoft/Nexus_Client/blob/main/Repository_Images/02abfae83f674165a695f32f6d562dfc.png]]

## Creating Entities
Entities are defined in XML Files. The template used follows the format below:


    <Name_Of_Entities_Group>

        <Name_Of_Entity>

            <Attributes>

                Primary Field,Field 1,Field 2

            </Attributes>

            <Icon>

                PathToSVG.svg

            </Icon>

        </Name_Of_Entity>

    </Name_Of_Entities_Group>

You can either re-define existing Entities (found in the XML Files under the 'Core' folder), or create new XML files in Modules to define custom Entities used by that Module.

#### WARNING: DO NOT CHANGE AN ENTITY AFTER USING IT IN A PROJECT. DEFINE A NEW ONE INSTEAD.