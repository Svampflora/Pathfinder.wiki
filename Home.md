Welcome to the Pathfinder wiki!

This is an Pathfinder program is designed to show a white mouse navigate a 2d grid using an A* algorithm. The grid can be modified to ad or remove obsticles for the mouse which is looking for a way to retrieve the cheese. The different entities can also be moved around on the grid using the mouse (drag and drop).

The project is undergoing major refactoring to improve shortcomings

Code Complexity: Some components (e.g., level, grid and pathfinding) are too tightly coupled and difficult to reuse or extend.
Scalability: The current architecture makes it difficult to add new features.
Readability: The codebase has become difficult to read and understand due to the objects not providing a clear api and being unintuative to use, their 
             member functions are often too long and complex.
Maintainability: There's a lack of separation between concerns which leads to code duplication and a pathfinder that is bigger and more complex than it 
                 needs to be.

I would also like to make the pathfinder object able to utalise multiple algorithms and not jusst A*.