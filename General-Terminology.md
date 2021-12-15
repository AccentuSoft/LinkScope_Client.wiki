- ``Entities`` or ``Items`` or ``Nodes``: These refer to the same thing: Entity objects. An entity is a dictionary of attributes, usually specific to its type.
  
- ``Nodes`` is most frequently used to refer to the representation of Entities on a Canvas, whereas the other terms refer to the JSON objects that hold the actual information about each Entity.
Nodes will appear on the Canvas either as a result of a Resolution or when manually dragged in it from 'DockBar One'.
  
- ``Canvas`` is the screen area that you are able to drag and manipulate entities on in ``LinkScope``
  
- ``Primary Field`` or ``Primary Key``: The first non-standard attribute belonging to each entity type. This is the first field in the Attributes section in the XML file where the entity is defined. For example, a ``Person`` entity has the following fields / attributes:
    -  ``Full Name``
    - ``Gender``
	
  Since the ``Full Name`` field is listed first, the primary attribute for the ``Person`` entity is ``Full Name``.
  
- ``Group Entity``: Entities can be grouped together under a single node, known as the 'Group Entity'.
  
- ``Notes``: Every Entity has a Notes field. This is where you could write special notes about the entity.

- ``Links``: Links are arrows drawn connecting the entities, creating the relations between them. 
  They demonstrate the course taken to end up to the result Entity, which is typically the Resolutions used to extract that piece of information.
  
- ``Resolutions``: Resolutions are the functions that make this software useful.
  Each one of them takes as input one or more entities and returns new entities linking them with the inputs.